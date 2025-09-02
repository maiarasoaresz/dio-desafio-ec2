# Comandos Essenciais para Gerenciamento de Instâncias EC2

## 1. Conexão via SSH
```bash
ssh -i minha-chave.pem ec2-user@ip-da-instancia
```

## 2. Atualizar o sistema
```bash
sudo yum update -y
```

## 3. Instalar o servidor Apache
```bash
sudo yum install httpd -y
```

## 4. Iniciar e habilitar o Apache
```bash
sudo systemctl start httpd
sudo systemctl enable httpd
```

## 5. Verificar status da instância
```bash
aws ec2 describe-instances
```
