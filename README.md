# Docker Script Linux
Script para instalar docker no ubuntu

A seguir, para instalar o docker com o script abaixo, basta copiar o script em um arquivo.sh e executar o privilégio +x para o arquivo.sh e rodar o arquivo ./arquivo.sh

```
echo '==============================='
echo 'Instalando docker...'
echo 'Script de Ronaldo César Torre '
echo '==============================='

echo '* Step 1'
echo 'Verificar dependencia de pacotes...'
echo 'Requer super usuário...'

sudo apt-get update

sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc podman-docker containerd runc | cut -f1)

echo '* Step 2'
echo 'Validar e adicionar chave de repositórios...'

# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update

echo '* Step 3'
echo 'Instalar pacotes do docker lastversion...'

sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

echo '* Step 4'
echo 'Habilitar e iniciar o serviço do docker...'

sudo systemctl status docker
sudo systemctl start docker

echo '* Step 5'
echo 'Incluir perssão ao usuario...'

sudo groupad docker
sudo usermod -aG docker $USER
newgrp docker

echo '* Step 6'
echo 'Exibir a versão instalada...'

docker version

echo ''
echo '==============================='
echo 'Fim da instalação do docker...'
echo '==============================='

```
