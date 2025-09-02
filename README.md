# **Gerenciamento de Instâncias EC2 na AWS** 🚀

Repositório criado para documentar o desafio prático da **DIO (Digital Innovation One)** sobre **gerenciamento de instâncias EC2 na AWS**.
Aqui você encontrará anotações, insights, comandos utilizados e prints da execução prática.

---

## **📌 Objetivo do Desafio**
- Aplicar conceitos aprendidos durante o curso;
- Gerenciar instâncias EC2 na AWS de forma prática;
- Documentar o processo para facilitar revisões futuras;
- Utilizar o **GitHub** para compartilhar a documentação técnica.

---

## **📂 Estrutura do Repositório**

```bash
📦 dio-desafio-ec2
├── README.md           # Documentação principal
├── /images             # Capturas de tela da prática
└── /scripts            # Comandos úteis
```

---

## **⚡ Conceitos Abordados**
- O que é a **AWS EC2** e seus principais casos de uso;
- Criação e configuração de instâncias EC2;
- Tipos de instâncias e seus custos;
- Acesso remoto via SSH;
- Configuração de **Security Groups**;
- Configuração de **Elastic IP**;
- Parada, reinício e exclusão de instâncias;
- Boas práticas de gerenciamento e segurança.

---

## **🛠️ Passo a Passo da Prática**

### **1. Acessando o Console AWS**
- Acesse: [https://aws.amazon.com/console/](https://aws.amazon.com/console/)
- Faça login com suas credenciais da AWS.

### **2. Criando uma Instância EC2**
1. Vá até o serviço **EC2**;
2. Clique em **Launch Instance**;
3. Escolha uma **Amazon Machine Image (AMI)**, como o Amazon Linux 2;
4. Selecione o tipo de instância (**t2.micro** para free tier);
5. Configure **chave SSH** para acesso remoto;
6. Ajuste **Security Groups** liberando a porta 22 (SSH) e, se necessário, a porta 80 (HTTP).

### **3. Acessando a Instância via SSH**
```bash
ssh -i minha-chave.pem ec2-user@ip-da-instancia
```

### **4. Configurando o Servidor**
```bash
sudo yum update -y
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
```

Depois, acesse o **IP público** da instância no navegador e verifique se o Apache está funcionando.

### **5. Finalizando a Instância**
- Pare a instância quando não precisar mais;
- Libere recursos para evitar custos.

---

## **📸 Capturas de Tela**

| Etapa | Descrição | Imagem |
|-------|-----------|--------|
| 1 | Criando a instância | ![Criação](images/criacao-instancia.png) |
| 2 | Configuração do Apache | ![Apache](images/apache-config.png) |
| 3 | Site funcionando | ![Site](images/site-ok.png) |

---

## **🧠 Insights e Aprendizados**
- Criação, configuração e acesso a instâncias EC2;
- Melhor entendimento sobre **Security Groups** e chaves SSH;
- Prática consolidou conceitos de **computação em nuvem**;
- Documentar ajuda muito para revisões futuras.

---

## **📚 Referências**
- [Documentação AWS – EC2](https://docs.aws.amazon.com/pt_br/ec2/)
- [Guia de Markdown para GitHub](https://docs.github.com/pt/get-started/writing-on-github)
- [GitHub Quick Start](https://docs.github.com/pt/get-started/quickstart)

---

## **🚀 Autor**
**Maiara Santos**  
📧 Email: maiarahorns@gmail.com  
📌 Projeto desenvolvido como parte do desafio **DIO**.
