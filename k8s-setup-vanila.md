# 🐳 Tutorial: Criando um Cluster Kubernetes na AWS EC2 (Ubuntu 24.04)

## 📌 Visão Geral

Este tutorial descreve como criar manualmente um **cluster Kubernetes** em instâncias **Amazon EC2**, utilizando a AMI:

```
ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-20251212
```

Ao final, você terá:

* 1 nó **Control Plane (master)**
* 2 **Worker Nodes**
* Uma aplicação NGINX acessível via **IP público da EC2**

---

## 📋 Pré-requisitos

* Conta AWS
* Chave SSH criada
* Security Group permitindo:

  * SSH (22)
  * Kubernetes API (6443)
  * NodePort (30000–32767)
  * Comunicação interna entre nós (VPC CIDR ou all traffic)
* Todas as instâncias na **mesma VPC**

---

## 🧱 Arquitetura do Cluster

| Nó       | Função        | Tipo sugerido |
| -------- | ------------- | ------------- |
| master   | Control Plane | t3.medium     |
| worker-1 | Worker        | t3.medium     |
| worker-2 | Worker        | t3.medium     |

---

## 🚀 Passo 1 – Provisionar as Instâncias EC2

🟡 **Executado na AWS (fora das instâncias)**

Crie **3 instâncias EC2** com:

* AMI:
  `ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-20251212`
* Tipo: `t3.medium`
* Disco: 20 GB (gp3)
* Mesmo Security Group para todas

---

## 🔧 Passo 2 – Configuração Base do Sistema

✅ **Executar em TODAS as máquinas (master e workers)**

### 2.1 Atualizar sistema

**Propósito**: Atualizar o índice de pacotes e instalar as versões mais recentes disponíveis, garantindo segurança e compatibilidade.

**O que faz cada comando**:
- `sudo apt update`: Atualiza a lista de pacotes disponíveis nos repositórios
- `sudo apt upgrade -y`: Instala as versões mais recentes de todos os pacotes já instalados (responde "sim" automaticamente)

**Resultado esperado**: Lista de pacotes sendo atualizados. Terminal mostra pacotes sendo baixados e instalados, finalizando sem erros.

```bash
sudo apt update && sudo apt upgrade -y
```

### 2.2 Desativar swap

**Propósito**: Remove a partição de swap permanentemente. O Kubernetes aloca memória de forma diferente e swap interfere nesse processo.

**O que faz cada comando**:
- `sudo swapoff -a`: Desativa swap imediatamente na sessão atual
- `sudo sed -i '/ swap / s/^/#/' /etc/fstab`: Comenta as linhas contendo "swap" no arquivo `/etc/fstab` para evitar reativação no reboot

**Resultado esperado**: Nenhuma mensagem de erro. Swap completamente desativado (pode verificar com `free -h`).

```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```

### 2.3 Habilitar módulos do kernel

**Propósito**: Carregar módulos do kernel necessários para networking avançado que Kubernetes depende.

**O que faz cada comando**:
- `cat <<EOF ... EOF`: Cria o arquivo `/etc/modules-load.d/k8s.conf` com dois módulos
- `overlay`: Sistema de arquivos em camadas (necessário para container storage do Docker)
- `br_netfilter`: Permite processamento de tráfego de bridge através de iptables (comunicação entre pods)
- `sudo modprobe`: Carrega os módulos no kernel imediatamente

**Resultado esperado**: Arquivo criado. Nenhuma mensagem de erro. Módulos carregados na memória.

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter
```

### 2.4 Ajustar parâmetros de rede

**Propósito**: Configurar o kernel para rotear tráfego entre pods através de iptables. Essencial para pods em diferentes nós se comunicarem.

**O que faz cada parâmetro**:
- `net.bridge.bridge-nf-call-iptables=1`: Faz tráfego IPv4 em bridges passar por iptables (necessário para segmentação de rede)
- `net.bridge.bridge-nf-call-ip6tables=1`: Mesmo para IPv6
- `net.ipv4.ip_forward=1`: Habilita o kernel a encaminhar pacotes entre interfaces de rede (fundamental para comunicação pod-to-pod)

**Resultado esperado**: Arquivo `/etc/sysctl.d/k8s.conf` criado. Terminal exibe `net.ipv4.ip_forward = 1` e outras variáveis sendo aplicadas.

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables=1
net.bridge.bridge-nf-call-ip6tables=1
net.ipv4.ip_forward=1
EOF

sudo sysctl --system
```

---

## 🐳 Passo 3 – Instalar Docker e cri-dockerd

### 3.1 Instalar Docker

**Propósito**: Instalar o Docker (container runtime) que será usado para executar containers de Kubernetes.

**O que faz cada comando**:
- `sudo apt install -y docker.io`: Instala o pacote Docker do repositório Ubuntu (respondendo "sim" automaticamente)
- `sudo systemctl enable docker`: Registra o Docker para iniciar automaticamente no boot
- `sudo systemctl start docker`: Inicia o serviço Docker imediatamente

**Resultado esperado**: Docker instalado e rodando. Comando `docker --version` mostra versão instalada.

```bash
sudo apt install -y docker.io
sudo systemctl enable docker
sudo systemctl start docker
```

---

### 3.2 Permitir uso do Docker sem sudo (opcional, mas recomendado)

**Propósito**: Adicionar o usuário `ubuntu` ao grupo `docker` para executar comandos Docker sem `sudo` (melhora usabilidade).

**O que faz cada comando**:
- `sudo usermod -aG docker ubuntu`: Adiciona o usuário `ubuntu` ao grupo `docker` (a flag `-aG` mantém outros grupos)
- `newgrp docker`: Ativa o novo grupo `docker` na sessão atual sem precisar fazer logout

**Resultado esperado**: Usuário adicionado ao grupo docker. Comando `docker ps` funciona sem `sudo`.

```bash
sudo usermod -aG docker ubuntu
newgrp docker
```

Validar se funciona:

```bash
docker ps
```

> ⚠️ Nota de segurança: usuários no grupo `docker` têm privilégios equivalentes a root. Use apenas em ambientes de desenvolvimento.

---

### 3.3 Instalar cri-dockerd (Ubuntu 24.04)

**Propósito**: Instalar o adaptador CRI para Docker. Este adaptador permite que o kubelet se comunique com o Docker através da interface CRI (Container Runtime Interface), que é o padrão do Kubernetes.

⚠️ Não existe pacote `.deb` oficial para Ubuntu 24.04 (Noble). Usaremos o **binário compilado (.tgz)**.

**O que faz cada comando**:
- `curl -LO ...`: Baixa o arquivo compactado do cri-dockerd v0.3.15
- `tar xvf ...`: Extrai o arquivo (verbose para mostrar o progresso)
- `sudo rm -rf /usr/local/bin/cri-dockerd`: Remove a versão anterior se existir
- `sudo mv ...`: Move o binário para o diretório padrão `/usr/local/bin`
- `sudo chmod +x ...`: Torna o arquivo executável

**Resultado esperado**: Arquivo `cri-dockerd` copiado para `/usr/local/bin/cri-dockerd` e executável.

```bash
curl -LO https://github.com/Mirantis/cri-dockerd/releases/download/v0.3.15/cri-dockerd-0.3.15.amd64.tgz
tar xvf cri-dockerd-0.3.15.amd64.tgz
sudo rm -rf /usr/local/bin/cri-dockerd
sudo mv cri-dockerd/cri-dockerd /usr/local/bin/cri-dockerd
sudo chmod +x /usr/local/bin/cri-dockerd
```

Validar instalação:

```bash
cri-dockerd --version
```

---

### 3.4 Criar serviço systemd do cri-dockerd

**Propósito**: Criar um arquivo de serviço systemd para que o cri-dockerd seja gerenciado pelo systemd (inicie no boot, restart automático, etc).

**O que faz cada comando**:
- `sudo tee /etc/systemd/system/cri-docker.service`: Cria arquivo de serviço systemd
  - `[Unit]`: Define metadados do serviço
  - `After=network.target docker.service`: Garante que Docker inicia antes de cri-dockerd
  - `Requires=docker.service`: Marca Docker como dependência obrigatória
  - `ExecStart`: Comando a executar quando o serviço inicia
  - `--container-runtime-endpoint unix:///var/run/cri-dockerd.sock`: Define o socket usado para comunicação CRI
  - `Restart=always`: Reinicia automaticamente se o processo morrer
  - `RestartSec=5`: Aguarda 5 segundos antes de reiniciar
- `sudo systemctl daemon-reload`: Recarrega os arquivos de serviço do systemd (necessário após criar/modificar um serviço)
- `sudo systemctl enable cri-docker`: Registra o serviço para iniciar automaticamente no boot
- `sudo systemctl start cri-docker`: Inicia o serviço imediatamente

**Resultado esperado**: Arquivo criado em `/etc/systemd/system/cri-docker.service`. Serviço rodando. Comando `systemctl status cri-docker` mostra "active (running)".

```bash
sudo tee /etc/systemd/system/cri-docker.service > /dev/null << 'EOF'
[Unit]
Description=CRI Docker
After=network.target docker.service
Requires=docker.service

[Service]
Type=simple
ExecStart=/usr/local/bin/cri-dockerd \
  --container-runtime-endpoint unix:///var/run/cri-dockerd.sock
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
```

Recarrega o systemd, habilita na inicialização e inicia o serviço:

```bash
sudo systemctl daemon-reload
sudo systemctl enable cri-docker
sudo systemctl start cri-docker
```

Verificar se está ativo:

```bash
systemctl status cri-docker
```

---

## ☸️ Passo 4 – Instalar Kubernetes (kubeadm, kubelet, kubectl)

**Propósito**: Instalar os componentes oficiais do Kubernetes a partir do repositório Google.

**O que faz cada comando**:
- `sudo apt install -y apt-transport-https ca-certificates curl`: Instala dependências para adicionar repositório com HTTPS seguro
- `curl -fsSL ... | sudo gpg --dearmor ...`: Baixa a chave GPG do repositório oficial Kubernetes e a converte para formato binário
- `echo ... | sudo tee /etc/apt/sources.list.d/kubernetes.list`: Adiciona o repositório oficial Kubernetes v1.30 ao APT
- `sudo apt update`: Atualiza a lista de pacotes (agora incluindo Kubernetes)
- `sudo apt install -y kubelet kubeadm kubectl`: Instala os três componentes:
  - `kubelet`: Agente que executa em cada nó, gerencia containers
  - `kubeadm`: Ferramenta para inicializar e gerenciar clusters
  - `kubectl`: Cliente CLI para interagir com o cluster
- `sudo apt-mark hold ...`: Congela as versões (bloqueia atualizações automáticas para evitar incompatibilidades)

**Resultado esperado**: Os três binários instalados em `/usr/bin/`. Comando `kubelet --version`, `kubeadm version`, `kubectl version --client` funcionam.

```bash
sudo apt install -y apt-transport-https ca-certificates curl

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key \
| sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /" \
| sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

---

## 🧠 Passo 5 – Inicializar o Control Plane

**Propósito**: Inicializar o Control Plane (master/nó de controle) que gerenciará todo o cluster.

**O que faz o comando**:
- `sudo kubeadm init`: Inicializa o Control Plane
  - `--cri-socket unix:///var/run/cri-dockerd.sock`: Diz ao kubeadm para usar cri-dockerd como container runtime
  - `--pod-network-cidr=192.168.0.0/16`: Define a faixa de IPs que pods podem usar (necessário para o Calico CNI)

**Resultado esperado**: 
- Kubeadm cria certificados, inicia o etcd, API server, controller-manager, scheduler
- Exibe um comando `kubeadm join` no final (copie este comando para adicionar workers)
- Terminal mostra "Your Kubernetes control-plane has initialized successfully!"

**Importante**: Guarde o comando `kubeadm join` exibido, você usará nos workers!

Inicializa o Control Plane (master) usando kubeadm. Este comando:
- Cria os certificados necessários
- Inicializa os componentes de controle (etcd, API server, etc.)
- Configura a rede pod com CIDR 192.168.0.0/16
- Usa cri-dockerd como container runtime

🟢 **Executar SOMENTE na máquina master**

⚠️ **NÃO execute este passo nos workers**

```bash
sudo kubeadm init \
  --cri-socket unix:///var/run/cri-dockerd.sock \
  --pod-network-cidr=192.168.0.0/16
```

### Configurar kubectl (master)

**Propósito**: Configurar o cliente kubectl (ferramenta para controlar o cluster) para ter permissão de acessar o cluster.

**O que faz cada comando**:
- `mkdir -p $HOME/.kube`: Cria o diretório `~/.kube` (diretório padrão para configurações kubectl)
- `sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config`: Copia o arquivo de credenciais do admin (gerado por kubeadm init) para o diretório padrão
- `sudo chown ...`: Muda o proprietário do arquivo para o usuário atual (necessário para usar kubectl sem sudo)

**Resultado esperado**: Arquivo `~/.kube/config` criado com permissões de usuário. Comando `kubectl cluster-info` funciona sem sudo.

```bash
mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

---

## 🌐 Passo 6 – Instalar CNI (Calico)

**Propósito**: Instalar o Calico, um plugin de rede (CNI - Container Network Interface) que possibilita comunicação entre pods em diferentes nós.

**Por que é necessário**: Sem um CNI, pods no mesmo nó conseguem se comunicar, mas pods em nós diferentes não conseguem. O Calico cria uma rede overlay que conecta todos os nós.

**O que faz o comando**:
- `kubectl apply -f ...`: Aplica o manifesto YAML do Calico ao cluster (cria deployments, daemonsets, políticas de rede)
- A URL aponta para a versão estável 3.27.0 do Calico no repositório oficial

**Resultado esperado**: 
- Pods de rede do Calico iniciam nos nós (podem levar alguns segundos)
- Comando `kubectl get nodes` mostra nós com status "Ready" (antes estava "NotReady")
- Pods conseguem se comunicar através dos nós

🟢 **Executar SOMENTE no master**

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml
```

Validar que o CNI está pronto (espere alguns segundos e execute):

```bash
kubectl get nodes
```

Todos os nós devem estar em estado "Ready" quando o Calico estiver completamente inicializado.

---

## 👷 Passo 7 – Adicionar Worker Nodes ao Cluster

**Propósito**: Adicionar os nós worker ao cluster para que possam executar pods de aplicação.

**O que faz cada comando**:
- `kubeadm token create --print-join-command`: Gera um novo token de autenticação e exibe o comando completo para adicionar workers (você pode usar o comando exibido no `kubeadm init`)
- O comando `kubeadm join` que será exibido contém:
  - IP e porta do API server master
  - Token de autenticação
  - Hash do certificado CA para validar o master

**Resultado esperado**: Comando de join exibido no terminal. Ao executá-lo em cada worker, o kubelet conecta ao master e se registra como worker.

🔵 **Executar SOMENTE nos workers**

No **master**, exiba o comando de join (ou copie o que foi exibido ao final do `kubeadm init`):

```bash
kubeadm token create --print-join-command
```

Execute **esse comando em cada worker** com o flag `--cri-socket`:

```bash
sudo kubeadm join <MASTER_IP>:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH> \
  --cri-socket unix:///var/run/cri-dockerd.sock
```

Cada worker mostrará mensagens de conexão e se registrará no cluster.

---

## 📦 Passo 8 – Deploy de Aplicação de Exemplo

**Propósito**: Criar e executar uma aplicação NGINX para validar que o cluster está funcionando.

**O que faz cada comando**:
- `kubectl create deployment nginx --image=nginx`: 
  - Cria um "Deployment" (descritor declarativo para executar containers)
  - Usará a imagem Docker `nginx` do Docker Hub
  - Cria 1 pod (réplica) inicialmente
  
- `kubectl expose deployment nginx --type=NodePort --port=80`:
  - Cria um "Service" para expor a aplicação
  - `--type=NodePort`: Abre uma porta em cada nó para acessar externamente (faixa 30000-32767)
  - `--port=80`: Tráfego externo na porta 80 (HTTP padrão)
  
- `kubectl get svc nginx`: Lista o serviço criado (importante para saber a porta NodePort atribuída)

**Resultado esperado**: 
- Deployment criado e pod NGINX iniciando
- Service criado com uma porta NodePort aleatória (ex: `80:30123/TCP`)
- Comando `kubectl get svc nginx` mostra a porta na coluna `PORT(S)`

🟢 **Executar SOMENTE no master**

```bash
kubectl create deployment nginx --image=nginx
kubectl expose deployment nginx --type=NodePort --port=80
kubectl get svc nginx
```

**Nota**: Anote a porta NodePort (valor em `PORT(S)`, ex: `80:30123/TCP`). Você usará nos passos seguintes.

---

## 🌍 Passo 9 – Acesso Externo à Aplicação

**Propósito**: Acessar a aplicação NGINX através do navegador para validar que todo o pipeline funciona (cluster → pods → service → rede externa).

**Como funciona**:
1. Você acessa `http://<IP_PUBLICO_WORKER>:<NODEPORT>` pelo navegador
2. A porta NodePort é aberta em TODOS os workers
3. O tráfego é encaminhado para o pod NGINX dentro do cluster
4. NGINX retorna a página padrão

**Resultado esperado**: Página HTML padrão do NGINX exibida no navegador (com logo e "Welcome to NGINX").

🟡 **Executado fora do cluster (seu computador)**

No navegador, substitua os valores:

```
http://<IP_PUBLICO_DA_EC2>:<NODEPORT>
```

**Exemplos práticos**:
- Se seu worker tem IP público `54.123.45.67` e NodePort é `30123`:
- URL: `http://54.123.45.67:30123`

Use o IP público de **qualquer worker node** (não do master). A porta NodePort foi obtida no `kubectl get svc nginx` anterior.

---

No navegador:

```
http://<IP_PUBLICO_DA_EC2>:<NODEPORT>
```

Use o IP público de **qualquer worker node** e a porta NodePort obtida no passo anterior.

---

## ✅ Resumo Rápido (quem executa o quê)

| Passo                | Master | Workers |
| -------------------- | ------ | ------- |
| Configuração base    | ✅      | ✅       |
| Docker + cri-dockerd | ✅      | ✅       |
| Instalar Kubernetes  | ✅      | ✅       |
| kubeadm init         | ✅      | ❌       |
| CNI                  | ✅      | ❌       |
| kubeadm join         | ❌      | ✅       |
| Deploy app           | ✅      | ❌       |

---

## 🎯 Conclusão

Você agora possui:

* Um cluster Kubernetes funcional em EC2
* Separação clara de responsabilidades entre master e workers
* Aplicação acessível via IP público
