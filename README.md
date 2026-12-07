# 🎂 Cartão Aniversário

O **Cartão Aniversário** é um projeto desenvolvido em Python para automatizar o envio de mensagens personalizadas de aniversário por e-mail.

A aplicação utiliza uma base de dados em JSON para armazenar informações dos aniversariantes, como nome, e-mail e data de nascimento. Diariamente, o sistema verifica quais pessoas fazem aniversário e, quando encontra uma correspondência, prepara e envia uma mensagem personalizada com conteúdo em HTML e imagem.

O envio é realizado por meio do protocolo SMTP do Gmail, enquanto a biblioteca Schedule é responsável pelo agendamento automático da execução.

O projeto foi desenvolvido com o objetivo de praticar automação em Python, manipulação de arquivos JSON, envio de e-mails e execução de tarefas programadas.

## ⚙️ Como funciona

1. **Leitura dos dados:** o sistema consulta os registros armazenados em um arquivo JSON.
2. **Verificação das datas:** compara o dia e o mês de nascimento com a data atual.
3. **Personalização:** prepara o conteúdo do e-mail de acordo com as informações do aniversariante.
4. **Envio de imagens:** utiliza codificação Base64 para representar imagens no conteúdo da mensagem.
5. **Envio automático:** utiliza SMTP do Gmail para enviar os cartões, com execução programada pela biblioteca Schedule.

## 📧 Prévia do e-mail

O e-mail é composto por uma mensagem personalizada em HTML, acompanhada de elementos visuais para tornar a experiência mais especial.

<p align="center">
  <img
    src="imagens/email-aniversario-privacidade.png"
    alt="Exemplo do cartão de aniversário enviado por e-mail"
    width="400"
  />
</p>

## 🛠️ Tecnologias e ferramentas

- **Python:** lógica e automação.
- **JSON:** armazenamento e leitura dos dados.
- **HTML:** estrutura e personalização das mensagens.
- **Base64:** codificação de imagens para utilização no conteúdo do e-mail.
- **SMTP (Gmail):** envio das mensagens.
- **Schedule:** agendamento da execução.
- **Python-dotenv:** carregamento de variáveis de ambiente.

## 🔒 Privacidade e segurança

- Todas as imagens apresentadas no repositório são meramente ilustrativas.
- Nomes, endereços de e-mail e datas de nascimento são dados fictícios ou reservados para demonstração.
- O arquivo JSON com os dados dos aniversariantes não foi disponibilizado no repositório.
- As credenciais originais de acesso ao e-mail não foram compartilhadas.
- As credenciais são armazenadas localmente em um arquivo `.env`, protegido pelo `.gitignore`.
- O repositório disponibiliza apenas o código necessário para demonstrar a estrutura de carregamento das variáveis de ambiente, sem expor os valores originais.

---

Projeto desenvolvido como iniciativa prática de aprendizado, explorando automação com Python, manipulação de dados e integração com serviços de e-mail.
