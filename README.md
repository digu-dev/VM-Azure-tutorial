# ☁️ Provisionamento de Máquina Virtual na Microsoft Azure

Este documento detalha o processo de criação de uma infraestrutura de computação em nuvem utilizando a plataforma Microsoft Azure, conforme realizado em **3 de abril de 2026**.

## 📌 Visão Geral da Implantação
A implantação consistiu na criação de uma instância Linux robusta e de baixo custo para fins de desenvolvimento/hospedagem.

* **Nome da VM:** `MyLowCostVM`
* **Sistema Operacional:** Ubuntu 24.04 LTS Server
* **Grupo de Recursos:** `MyLowCostVM_group`
* **ID da Correlação:** `aea81d64-4156-49a8-b069-de4c...`

---

## 🛠️ Recursos Criados
Durante o processo de provisionamento, a Azure gera automaticamente uma pilha de recursos interdependentes:

| Recurso | Tipo | Descrição |
| :--- | :--- | :--- |
| **MyLowCostVM** | Virtual Machine | A unidade de processamento e memória. |
| **mylowcostvm492** | Network Interface | A placa de rede virtual que conecta a VM à rede. |
| **MyLowCostVM-vnet** | Virtual Network | Rede privada isolada dentro da Azure. |
| **MyLowCostVM-nsg** | Network Security Group | Firewall configurado para permitir tráfego (ex: SSH/Porta 22). |
| **MyLowCostVM-ip** | Public IP address | Endereço estático/dinâmico para acesso via Internet. |

---

## 🚀 Passo a Passo da Configuração

### 1. Configurações Iniciais
1. Acesse o portal [portal.azure.com](https://portal.azure.com).
2. Selecione **"Criar um recurso"** e escolha **"Virtual Machine"**.
3. No campo **Resource Group**, criamos o `MyLowCostVM_group`.
4. Definimos a imagem como **Ubuntu 24.04 LTS Server - x64 Gen2**.

### 2. Rede e Segurança
* Configuramos uma nova **VNet** e uma sub-rede para isolamento.
* O **Network Security Group (NSG)** foi gerado para garantir que apenas portas autorizadas fiquem expostas.

### 3. Validação e Deployment
* Após a validação final, o deployment foi iniciado.
* A tela de **"Deployment is in progress"** monitora a criação de cada componente em tempo real.

---

## 💻 Como Acessar a Máquina
Assim que o status mudar para "Your deployment is complete", utilize o terminal de sua preferência:

```bash
# Conectando via SSH
ssh -i <sua-chave-privada>.pem usuario@<ip-publico-da-vm>
