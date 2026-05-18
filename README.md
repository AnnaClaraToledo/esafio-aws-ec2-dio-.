# desafio-aws-ec2-dio-.

# Gerenciamento e Configuração de Instâncias Amazon EC2 🚀

Este repositório foi desenvolvido para consolidar, estruturar e documentar os conhecimentos práticos e teóricos adquiridos durante o laboratório de infraestrutura em nuvem da AWS, focado no provisionamento e administração de instâncias virtuais utilizando o **Amazon EC2 (Elastic Compute Cloud)**.

O objetivo principal deste projeto é servir como um guia de referência técnica sobre computação elástica, cobrindo desde a escolha correta do sistema operacional até políticas rígidas de segurança de rede e boas práticas de controle de faturamento (billing).

---

## 🏗️ Conceitos Arquiteturais Abordados

Durante a execução do desafio, foram explorados os pilares fundamentais que compõem a infraestrutura global e os serviços centrais de computação da AWS:

* **Amazon EC2 (IaaS):** Modelo de Infraestrutura como Serviço que oferece capacidade computacional virtualizada e segura na nuvem. Oferece controle total sobre o sistema operacional (OS) das instâncias criadas.
* **AMI (Amazon Machine Image):** Modelos pré-configurados que contêm o sistema operacional, servidor de aplicações e softwares necessários para lançar uma instância (ex: Ubuntu Server, Amazon Linux, Windows Server).
* **Famílias e Tipos de Instâncias:** Diferenciação de hardware virtualizado com base no caso de uso (otimizadas para computação, memória, armazenamento ou uso geral). No laboratório, utilizou-se a classe `t2.micro` para aproveitamento do *AWS Free Tier*.
* **EBS (Elastic Block Store) & Snapshots:** Volumes de armazenamento em bloco persistentes acoplados às instâncias. Os *snapshots* foram analisados como cópias de segurança incrementais (backups) atreladas a um ponto no tempo.
* **Security Groups (Firewall Virtual):** Camada de segurança que atua como um firewall virtual para controlar o tráfego de entrada (Inbound) e saída (Outbound) em nível de instância.
* **Infraestrutura Global (Regiões e AZs):** Entendimento de como os recursos são distribuídos geograficamente para garantir conformidade legal (*compliance*), baixa latência e resiliência (alta disponibilidade através de múltiplas *Availability Zones*).

---

## 🛠️ Passo a Passo da Implementação

### 1. Seleção da AMI e Tipo de Instância
* **Escolha do Sistema Operacional:** Seleção de uma imagem estável (como *Ubuntu Server LTS* ou *Amazon Linux 2023*) qualificada no nível gratuito.
* **Dimensionamento:** Configuração da instância utilizando a família `t2.micro` (1 vCPU e 1 GiB de memória RAM), ideal para testes de desenvolvimento e homologação sem geração de custos.

### 2. Governança de Acesso e Pares de Chaves (Key Pairs)
* Criação de um par de chaves criptográficas RSA (`.pem` ou `.ppk`) para garantir o acesso remoto seguro através de criptografia assimétrica.
* Definição de permissões restritas no arquivo de chave local (`chmod 400`) para evitar vulnerabilidades de leitura por terceiros.

### 3. Arquitetura de Redes e Segurança (Security Groups)
Configuração minuciosa das regras de firewall virtual para respeitar o princípio do menor privilégio:
* **Porta 22 (SSH):** Liberada temporariamente e, idealmente, restrita para o endereço IP público específico do administrador, mitigando ataques de força bruta.
* **Portas 80/443 (HTTP/HTTPS):** Liberadas para o tráfego público de internet (`0.0.0.0/0`) caso a instância atue como um servidor web.

### 4. Gestão de Armazenamento e Persistência
* Provisionamento de um volume EBS do tipo SSD de uso geral (gp3).
* Estudo de ciclo de vida do armazenamento, compreendendo o comportamento do volume em caso de terminação acidental da instância.

---

## 🔒 Boas Práticas de Segurança e Custos Aplicadas

Para elevar o nível técnico do projeto, foram documentadas as seguintes diretrizes essenciais recomendadas pela AWS:

1.  **Isolamento da Conta Root:** A conta principal (*root*) jamais deve ser utilizada para o desenvolvimento ou tarefas cotidianas. Criação de usuários específicos através do **AWS IAM (Identity and Access Management)** com permissões granulares.
2.  **Proteção contra Exposição de Credenciais:** Atenção rigorosa para nunca incluir chaves de acesso (`AWS_ACCESS_KEY_ID`), tokens ou senhas diretamente no código-fonte ou em repositórios públicos, prevenindo a criação não autorizada de recursos por pessoas mal-intencionadas.
3.  **Controle Orçamentário (AWS Budgets):** Configuração de alertas de faturamento (*billing*) para emitir notificações automáticas caso a projeção de gastos alcance o limite estipulado.
4.  **Elasticidade e Desligamento Eficiente:** Instâncias EC2 cobram pelo tempo de uso. Portanto, recursos de teste devem ser interrompidos (*Stopped*) ou terminados (*Terminated*) quando não estiverem ativos.

---

## 💡 Insights e Aprendizados Técnicos

* **Escalabilidade Vertical vs. Horizontal:** Compreensão prática de que mudar o tipo da instância para aumentar CPU e RAM é uma abordagem vertical (limitações físicas e necessidade de *downtime*), enquanto adicionar novas instâncias idênticas em cluster caracteriza uma abordagem horizontal elástica.
* **Automação via Linha de Comando:** Além do Console AWS, foi analisada a viabilidade de gestão através do **AWS CLI** e do **AWS CloudShell**, permitindo a execução de comandos diretamente do navegador, sem instalação local.
* **Abstração e Responsabilidade Compartilhada:** O EC2, sendo um serviço IaaS, entrega total controle sobre o sistema operacional. Isso dá máxima flexibilidade de customização, mas exige o compromisso de manter o sistema devidamente atualizado e protegido com os últimos patches de segurança.

---

## ⚙️ Como Executar o Acesso à Instância (Exemplo de Comando)

Para realizar a conexão segura à instância provisionada a partir de um terminal local (Linux/macOS) ou PowerShell configurado:

```bash
# Definir permissão de leitura restrita para a chave privada
chmod 400 sua-chave-privada.pem

# Conectar via SSH utilizando o IP público da instância EC2
ssh -i "sua-chave-privada.pem" ubuntu@ec2-ip-publico.compute-1.amazonaws.com
