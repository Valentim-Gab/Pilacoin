<div align="center">

# Pilacoin

**Minerador, validador e carteira de uma criptomoeda acadêmica, com API em Spring Boot e interface em Next.js atualizada em tempo real.**

Português | [English](README.en.md)

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js_14-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

---

## Sobre o projeto

O **Pilacoin** é uma criptomoeda criada para fins didáticos no curso de **Sistemas para Internet da UFSM** (2023). Cada aluno desenvolve o seu próprio sistema, que se conecta a um **servidor central da turma via RabbitMQ** para participar da rede: minerar moedas, validar o trabalho dos colegas, minerar blocos e transferir moedas entre usuários.

Este repositório contém a minha implementação completa, dividida em duas partes:

- **`pilacoin/`**: API em **Spring Boot** que minera e valida *pilacoins* e blocos usando *proof-of-work*, assina tudo com **RSA**, conversa com o servidor por **filas AMQP** e guarda as moedas em **PostgreSQL**.
- **`pilacoin-wallet/`**: carteira web em **Next.js** que mostra o saldo, lista as moedas, permite transferências e exibe o **log da mineração ao vivo** via **WebSocket (STOMP)**.

O objetivo da disciplina era aplicar padrões de projeto (MVC, Repository/DAO, Singleton…) em uma aplicação distribuída real, com concorrência, mensageria e criptografia.

## Funcionalidades

- **Mineração de Pilacoins**: gera *nonces* aleatórios de 256 bits até o hash SHA-256 da moeda ficar abaixo da dificuldade atual da rede.
- **Validação de Pilacoins**: consome as moedas mineradas por outros alunos, confere o hash, **assina a validação com RSA** e publica o resultado.
- **Mineração e validação de blocos**: mesmo processo de *proof-of-work* aplicado aos blocos da cadeia, encadeados pelo *nonce* do bloco anterior.
- **Par de chaves RSA persistente**: gerado na primeira execução e reaproveitado para assinar e identificar o usuário na rede.
- **Sincronização com o servidor**: consulta periódica das moedas do usuário e atualização do status no banco.
- **Transferência** de Pilacoins para outros usuários da rede.
- **Painel em tempo real**: quatro consoles ao vivo na carteira (mineração e validação de moedas e de blocos) e saldo atualizado a cada 5 segundos.
- **Ambiente completo em Docker**: API, carteira e banco sobem com um único `docker compose up`.

## Arquitetura

```mermaid
flowchart LR
    subgraph Local["Meu sistema"]
        W["Carteira<br/>Next.js 14"]
        A["API<br/>Spring Boot 3"]
        D[("PostgreSQL")]
    end
    S[("Servidor RabbitMQ<br/>da turma")]

    W -- "REST (fetch)" --> A
    A -- "WebSocket / STOMP<br/>logs e saldo" --> W
    A -- "JPA / Hibernate" --> D
    A <-- "AMQP<br/>dificuldade, moedas, blocos,<br/>consultas e transferências" --> S
```

**Fluxo da mineração:**

1. O servidor publica a **dificuldade** atual na fila `dificuldade`.
2. Uma *thread* dedicada gera *nonces* até o hash da moeda ser menor que a dificuldade.
3. A moeda minerada vai para a fila `pila-minerado`, onde os outros alunos a validam.
4. As validações assinadas voltam ao servidor, e a moeda passa a contar no saldo, sincronizado no banco e enviado à carteira por WebSocket.

## Tecnologias

### Backend (`pilacoin/`)

| Tecnologia | Para quê |
| --- | --- |
| **Java 17** + **Spring Boot 3.1** | Base da API e injeção de dependências |
| **Spring AMQP (RabbitMQ)** | `@RabbitListener` e `RabbitTemplate` para as 12 filas da rede (dificuldade, mineração, validação, blocos, consultas, transferências, relatórios) |
| **Spring WebSocket (STOMP)** | Envio dos logs de mineração e do saldo para a carteira em tempo real |
| **Spring Data JPA** + **PostgreSQL** | Persistência das moedas e dos usuários |
| **Spring Security** | Configuração de CORS e liberação dos endpoints da carteira |
| **Java Cryptography (RSA + SHA-256)** | Geração do par de chaves, hash das moedas e assinatura das validações |
| **Threads** | Mineração contínua, sincronização com o servidor e emissão do saldo em paralelo |
| **Jackson** | Serialização das mensagens JSON trocadas com o servidor |
| **Lombok** | Redução de *boilerplate* nos modelos (`@Builder`, `@Data`) |

### Frontend (`pilacoin-wallet/`)

| Tecnologia | Para quê |
| --- | --- |
| **Next.js 14 (App Router)** + **React 18** + **TypeScript** | Estrutura da carteira e rotas dinâmicas (`/pilacoin/[nonce]`) |
| **@stomp/stompjs** | Conexão WebSocket com a API para os consoles e o saldo ao vivo |
| **Tailwind CSS** + **Sass** | Estilização e responsividade |
| **shadcn/ui (Radix UI)** | Tabela, formulários, botões e diálogos |
| **React Hook Form** + **Zod** | Formulário de usuário com validação |
| **Iconify** + **Lucide** | Ícones |

### Infraestrutura

| Tecnologia | Para quê |
| --- | --- |
| **Docker** + **Docker Compose** | Containers da API, da carteira e do PostgreSQL |
| **Oracle Cloud (VM Ubuntu)** | Hospedagem durante a disciplina |

## Destaques técnicos

- **Proof-of-work na prática**: o laço de mineração gera números aleatórios de 256 bits e compara o hash SHA-256 do JSON da moeda com a dificuldade recebida em hexadecimal (`BigInteger`).
- **Assinatura digital**: as validações são assinadas com a chave privada RSA do usuário, e a chave pública identifica quem minerou e quem validou.
- **Concorrência**: mineração de moedas, mineração de blocos, sincronização com o servidor e emissão do saldo rodam em *threads* independentes, sem travar a API.
- **Sistema orientado a eventos**: toda a comunicação com a rede é assíncrona, por filas, e o próprio sistema reencaminha mensagens que não deve processar (por exemplo, as moedas mineradas por ele mesmo).
- **Tempo real ponta a ponta**: do `RabbitListener` no backend até o console na tela, cada evento de mineração chega ao navegador via STOMP.

## Estrutura do projeto

```
pilacoin/
├── docker-compose.yaml        # Carteira + API + PostgreSQL
├── pilacoin/                  # API Spring Boot
│   ├── pom.xml
│   ├── Dockerfile
│   └── src/main/java/br/ufsm/csi/pilacoin/
│       ├── controller/        # Endpoints REST (/pilacoin, /user)
│       ├── service/           # Mineração, validação, blocos, transferências, sincronização
│       ├── web/               # Configuração e envio via WebSocket
│       ├── model/             # Entidades JPA e JSONs da rede
│       ├── repository/        # Spring Data
│       ├── security/          # CORS e regras de acesso
│       └── utils/             # Criptografia (RSA, SHA-256) e utilitários
└── pilacoin-wallet/           # Carteira Next.js
    ├── Dockerfile
    └── src/
        ├── app/               # Páginas: início, trade, pilacoin/[nonce], account
        ├── components/        # Minerador ao vivo, cards, formulários, UI (shadcn)
        ├── services/          # Chamadas à API
        └── interfaces/        # Tipos TypeScript
```

## Como executar

### Pré-requisitos

- [Docker](https://www.docker.com/) e Docker Compose
- Acesso a um servidor RabbitMQ que implemente o protocolo do Pilacoin (o da disciplina)

### 1. Configure a conexão

Preencha o host e as credenciais do RabbitMQ e do banco em `pilacoin/src/main/resources/application.properties`, e a URL da API em `pilacoin-wallet/.env` (veja o `.env.example`):

```env
API_URL="http://localhost:8080"
```

### 2. Suba tudo com Docker

```bash
docker compose up --build
```

| Serviço | Endereço |
| --- | --- |
| Carteira | http://localhost:3044 |
| API | http://localhost:8081 |
| PostgreSQL | localhost:5433 |

### Rodando sem Docker

```bash
# API
cd pilacoin
./mvnw spring-boot:run

# Carteira
cd pilacoin-wallet
pnpm install
pnpm dev
```

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/valentim-gab/)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github)](https://github.com/Valentim-Gab)
