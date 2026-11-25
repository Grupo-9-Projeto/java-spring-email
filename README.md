# java-spring-email · Cadastro e envio de token de acesso do Argos

Microsserviço em **Java / Spring Boot** do projeto **Argos**. Ele recebe o pedido de criação de um usuário, **gera um token de acesso**, grava o usuário como pendente na tabela `usuario` do banco `argos_db` e **envia o token por e-mail**. Com o token em mãos, a pessoa conclui o próprio cadastro no site.

Faz parte do ecossistema Argos:

- [`site-institucional`](https://github.com/Grupo-9-Projeto/site-institucional): front-end, onde a pessoa digita o token para concluir o cadastro.
- [`web-data-viz`](https://github.com/Grupo-9-Projeto/web-data-viz): back-end da plataforma. **É ele quem chama este serviço** e quem valida o token no cadastro.
- [`java-jira`](https://github.com/Grupo-9-Projeto/java-jira): serviço de alertas e chamados no Jira (não se comunica diretamente com este).

---

## Sumário

1. [Visão geral](#1-visão-geral)
2. [Stack técnica](#2-stack-técnica)
3. [Estrutura de pacotes](#3-estrutura-de-pacotes)
4. [Modelo de dados](#4-modelo-de-dados)
5. [API REST](#5-api-rest)
6. [Serviço de e-mail](#6-serviço-de-e-mail-emailservice)
7. [Configuração](#7-configuração)
8. [Como executar](#8-como-executar)
9. [Docker](#9-docker)
10. [Problemas comuns](#10-problemas-comuns)
11. [Pontos em aberto e dívidas técnicas](#11-pontos-em-aberto-e-dívidas-técnicas)
12. [Repositórios relacionados](#12-repositórios-relacionados)

---

## 1. Visão geral

| | |
|---|---|
| **O que faz** | Cria um usuário pendente, gera um token e envia o token por e-mail |
| **Entrada** | `POST /usuarios/criar-usuario` |
| **Saída** | Registro na tabela `usuario` e e-mail enviado por SMTP (Gmail) |
| **Quem chama** | `web-data-viz`, nos fluxos de convite de gerente e de analista |
| **Porta** | `3333` (`server.port`) |
| **Banco** | MySQL `argos_db`, a mesma tabela `usuario` usada pelo `web-data-viz` |

### O fluxo de convite, do começo ao fim

```
super / gerente (site) ──► web-data-viz ──► java-spring-email (este serviço)
                                                  │
                                                  ├─ grava usuário pendente + token na tabela usuario
                                                  └─ envia e-mail com o token ──► pessoa convidada
                                                                                        │
 site (cadastro.html) ◄────────── digita nome, senha e token ◄──────────────────────────┘
        │
        ▼
 web-data-viz  POST /usuarios/cadastrar  (confere e-mail + token, grava nome e senha, apaga o token)
```

1. Um **super** convida um gerente (`/usuarios/cadastrar_gerente`) ou um **gerente** convida um analista (`/funcionarios/criar_funcionario`). O `web-data-viz` verifica se o e-mail já existe e chama este serviço em `http://localhost:3333/usuarios/criar-usuario`.
2. Este serviço grava o usuário com o token e dispara o e-mail.
3. A pessoa recebe o e-mail, abre a tela de cadastro do site e informa nome, senha e o token.
4. O `web-data-viz` confere e-mail e token na tabela `usuario`, grava nome e senha, ativa a conta e apaga o token.

**Este serviço não valida o token.** Ele só gera, grava e envia. A validação é feita pelo `web-data-viz` (passo 4).

---

## 2. Stack técnica

| Camada | Tecnologia |
|---|---|
| Linguagem | Java 21 |
| Framework | Spring Boot 4.1.1 (`spring-boot-starter-parent`) |
| Web | `spring-boot-starter-webmvc` (o `pom.xml` também declara `spring-boot-starter-web`) |
| Persistência | `spring-boot-starter-data-jpa` (Hibernate) |
| Banco de dados | MySQL (`mysql-connector-j`) |
| E-mail | `spring-boot-starter-mail` + Jakarta Mail API (`jakarta.mail.*`) |
| Desenvolvimento | `spring-boot-devtools` |
| Boilerplate | Lombok (`@Getter`, `@Setter`, `@NoArgsConstructor`) |
| Build | Maven (wrapper incluso: `mvnw` / `mvnw.cmd`) |
| Testes | `spring-boot-starter-test` e variantes (`data-jpa`, `webmvc`, `mail`); hoje só existe o teste de contexto |
| Container | Dockerfile em duas etapas (`maven:3.9.9-amazoncorretto-21` e `amazoncorretto:21-alpine`) |

---

## 3. Estrutura de pacotes

```
java-spring-email/
├── Dockerfile / .dockerignore
├── pom.xml
├── mvnw / mvnw.cmd
└── src/main/
    ├── java/com/argos/
    │   ├── ArgosApplication.java        # Ponto de entrada (@SpringBootApplication)
    │   ├── controller/
    │   │   └── UsuarioController.java   # Camada REST
    │   ├── dtos/
    │   │   └── UsuarioRequest.java      # DTO de entrada (payload da API)
    │   ├── entity/
    │   │   └── Usuario.java             # Entidade JPA da tabela `usuario`
    │   ├── repository/
    │   │   └── UsuarioRepository.java   # JpaRepository<Usuario, Long>
    │   └── service/
    │       ├── UsuarioService.java      # Criação do usuário e geração do token
    │       └── EmailService.java        # Montagem e envio do e-mail via SMTP
    └── resources/
        └── application.properties       # Banco, e-mail e porta
```

Arquitetura em camadas (Controller → Service → Repository), sem DTO de saída e sem validação de entrada (Bean Validation).

---

## 4. Modelo de dados

Este serviço **não cria tabelas** (`spring.jpa.hibernate.ddl-auto=none`). Ele usa a tabela `usuario` do banco `argos_db`, **a mesma do `web-data-viz`**, criada pelo script de tabelas daquele repositório (ou pelo `database-scripts`).

### Entidade `Usuario` (tabela `usuario`)

A entidade mapeia só as colunas que este serviço preenche:

| Campo Java | Coluna | Observações |
|---|---|---|
| `id` | `id` | Chave primária, `GenerationType.IDENTITY` |
| `fk_empresa_fornecedora` | `fk_empresa_fornecedora` | **Sempre `1`** (a fornecedora Cisco), fixo no `UsuarioService` |
| `gestor_id` | `gestor_id` | Quem convidou, vem do payload |
| `email` | `email` | E-mail do convidado |
| `cargo` | `cargo` | `gerente` ou `analista`, vem do payload |
| `token` | `token` | Token de acesso gerado no momento da criação |

As demais colunas da tabela (`nome`, `senha_hash`, `ativo`, `criacao`) **não são mapeadas aqui**: o `nome` e a `senha_hash` são preenchidos depois, quando a pessoa conclui o cadastro no `web-data-viz`, e `ativo` e `criacao` recebem os valores padrão do banco.

> No script de tabelas do `web-data-viz`, `nome` é `NOT NULL` e não tem valor padrão. Como este serviço não envia `nome` no `INSERT`, um MySQL em modo estrito recusa a gravação. Se a criação de usuário falhar com `Field 'nome' doesn't have a default value`, confira a definição da coluna no seu banco.

### DTO `UsuarioRequest` (payload de entrada)

```json
{
  "email": "usuario@empresa.com",
  "cargo": "analista",
  "gestor_id": 3
}
```

O nome do campo é `gestor_id`, com sublinhado, como o `web-data-viz` envia. O `empresaId` não é mais aceito: a empresa fornecedora é fixa.

---

## 5. API REST

### `POST /usuarios/criar-usuario`

Cria um usuário pendente e dispara o e-mail com o token.

**Request body**

```json
{
  "email": "usuario@empresa.com",
  "cargo": "analista",
  "gestor_id": 3
}
```

**Comportamento**

1. Recebe o `UsuarioRequest`.
2. Gera um token aleatório de **16 caracteres** (`A–Z` e `0–9`) em `UsuarioService.gerarTokenAleatorio()`.
3. Monta a entidade `Usuario` com `cargo`, `email`, `gestor_id`, `fk_empresa_fornecedora = 1` e o token.
4. Grava com `UsuarioRepository.save()`. O token é salvo **antes** de o e-mail ser enviado.
5. Chama `EmailService.enviarEmail(usuario, token)`, que monta o HTML e envia pelo SMTP.

**Resposta**

O método do controller é `void`, então a resposta é **`200 OK` sem corpo**, inclusive quando o envio do e-mail falha (a exceção é só impressa no console). Um erro ao gravar no banco gera `500`.

Não há tratamento para e-mail duplicado, `gestor_id` inexistente ou payload incompleto. Nos fluxos normais, o `web-data-viz` já confere se o e-mail existe antes de chamar.

O controller libera CORS para qualquer origem (`@CrossOrigin(origins = "*")`) e **não exige autenticação**.

---

## 6. Serviço de e-mail (`EmailService`)

- Usa a API **Jakarta Mail** diretamente (`Session` e `Transport`), apenas com o `MimeMessageHelper` do Spring para montar a mensagem. Não usa o `JavaMailSender`.
- Conexão SMTP em `smtp.gmail.com`, porta `587`, com `STARTTLS` e autenticação.
- **O usuário e a senha do SMTP estão escritos na própria classe** e não vêm do `application.properties`. As chaves `spring.mail.*` do arquivo de propriedades não têm efeito hoje.
- Remetente exibido como **"Argos"**. Assunto fixo: **"Código de verificação de cadastro - Argos"**.
- O corpo é um HTML em *text block*, com cabeçalho (logo), caixa de destaque com o token e instruções. O token entra por `String.replace` no marcador `${tokenAcesso}`.
- A logo do cabeçalho é carregada de `raw.githubusercontent.com`, do repositório `site-institucional`. Sem internet ou sem acesso ao GitHub, o e-mail aparece sem a imagem.
- Se o envio falhar (`MessagingException`), o erro só vai para o console. O usuário continua gravado e o chamador recebe `200`.

---

## 7. Configuração

A configuração fica em `src/main/resources/application.properties`:

```properties
spring.application.name=argos

# Banco de dados
spring.datasource.url=jdbc:mysql://localhost:3306/argos_db?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
spring.datasource.username=SEU_USUARIO
spring.datasource.password=SUA_SENHA

spring.jpa.hibernate.ddl-auto=none
spring.jpa.show-sql=true

# Servidor de e-mail (hoje sem efeito, veja a seção 6)
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=seu-email@gmail.com
spring.mail.password=SUA_SENHA_DE_APP
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true

server.port=3333
```

| Propriedade | Descrição |
|---|---|
| `spring.datasource.*` | Conexão com o `argos_db`. Use o mesmo banco do `web-data-viz` |
| `spring.jpa.hibernate.ddl-auto` | `none`: o schema não é criado nem alterado pelo Hibernate |
| `spring.jpa.show-sql` | Mostra o SQL no console (útil no desenvolvimento) |
| `spring.mail.*` | Reservado para o envio de e-mail. **Não é lido pelo `EmailService` atual** |
| `server.port` | Porta do serviço. O `web-data-viz` espera `3333` |

> O `application.properties` contém senhas. Não publique o arquivo preenchido. Para trocar valores sem editar o arquivo, use variáveis de ambiente (`SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`).

---

## 8. Como executar

### Pré-requisitos

- Java 21 (ou Docker)
- MySQL 8 com o `argos_db` criado e a tabela `usuario` existente (script do `web-data-viz` ou do `database-scripts`)
- Uma conta Gmail com **senha de app** para o envio dos e-mails
- Para testar o fluxo completo, o `web-data-viz` rodando

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/Grupo-9-Projeto/java-spring-email.git
cd java-spring-email

# 2. Ajuste src/main/resources/application.properties (banco e porta)

# 3. Execute (Windows: .\mvnw.cmd spring-boot:run)
./mvnw spring-boot:run
```

Para gerar o `.jar` e rodar sem o Maven:

```bash
./mvnw clean package -DskipTests
java -jar target/argos-0.0.1-SNAPSHOT.jar
```

O serviço sobe em `http://localhost:3333`.

### Teste rápido

O `gestor_id` precisa ser o `id_usuario` de um usuário que já exista (por exemplo, o super admin, de `id = 1`):

```bash
curl -X POST http://localhost:3333/usuarios/criar-usuario \
  -H "Content-Type: application/json" \
  -d '{
        "email": "teste@exemplo.com",
        "cargo": "analista",
        "gestor_id": 1
      }'
```

A resposta é `200` sem corpo. Se o SMTP estiver configurado, o e-mail chega com o token, e a linha aparece na tabela `usuario`:

```sql
SELECT id_usuario, email, cargo, gestor_id, token, ativo FROM usuario WHERE email = 'teste@exemplo.com';
```

No console, `Sucesso!` indica que o e-mail foi enviado.

---

## 9. Docker

O `Dockerfile` compila o projeto na própria imagem e roda o `.jar` em `amazoncorretto:21-alpine`, com o fuso `America/Sao_Paulo`.

```bash
docker build -t argos-email .

docker run -d --name argos-email -p 3333:3333 \
  -e SPRING_DATASOURCE_URL="jdbc:mysql://<host-do-mysql>:3306/argos_db?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC" \
  -e SPRING_DATASOURCE_USERNAME=<usuario> \
  -e SPRING_DATASOURCE_PASSWORD=<senha> \
  argos-email
```

Pontos de atenção:

- **A porta do `EXPOSE` está errada.** O `Dockerfile` declara `EXPOSE 8082`, mas o serviço escuta em `3333`. Publique a porta real (`-p 3333:3333`) e corrija o `EXPOSE`.
- **`localhost` no container é o próprio container.** Use o endereço real do MySQL (ou `host.docker.internal` no Docker Desktop).
- O `web-data-viz` chama `http://localhost:3333`. Se ele também rodar em container, esse endereço não alcança este serviço (veja a [seção 11](#11-pontos-em-aberto-e-dívidas-técnicas)).
- **Segredos dentro da imagem:** o `.dockerignore` não exclui o `application.properties`, e a senha do SMTP está no código-fonte. Ambos vão para a imagem. Não publique essa imagem em um registro público.

---

## 10. Problemas comuns

| Sintoma | Causa provável | Solução |
|---|---|---|
| A resposta é `200`, mas o e-mail não chega | Falha no SMTP (só aparece no console), senha de app inválida ou revogada, e-mail na caixa de spam | Veja o console do serviço e confira a conta do Gmail |
| `AuthenticationFailedException` no console | Credenciais do Gmail recusadas | Gere uma nova senha de app e atualize o `EmailService` |
| `Field 'nome' doesn't have a default value` | A coluna `nome` é `NOT NULL` no banco e o serviço não preenche | Ajuste a coluna ou o serviço (seção 4) |
| `Cannot add or update a child row ... fk_usuario_gestor` | `gestor_id` não existe na tabela `usuario` | Envie o `id_usuario` de um usuário existente |
| `Table 'argos_db.usuario' doesn't exist` | Tabelas não criadas (`ddl-auto=none`) | Rode o script de tabelas do `web-data-viz` ou do `database-scripts` |
| `Communications link failure` ao subir | MySQL fora do ar ou URL errada | Confira o host, a porta e o `spring.datasource.url` |
| `web-data-viz` responde `502` ao criar analista | Este serviço fora do ar ou em outra porta | Suba o serviço na porta `3333` |
| Convite de gerente devolve o token na resposta | O `web-data-viz` não alcançou este serviço e usou o plano B | Suba o serviço e convide de novo, ou entregue o token manualmente |
| E-mail chega sem a logo | O cliente de e-mail bloqueou imagens ou não alcançou o GitHub | Habilite as imagens; a logo vem do repositório `site-institucional` |
| A porta publicada no Docker não responde | Publicou `8082` (do `EXPOSE`) em vez de `3333` | Use `-p 3333:3333` |

---

## 11. Pontos em aberto e dívidas técnicas

Refletem o estado atual do código, não requisitos formais.

**Segurança**

- **Senha do SMTP escrita no código:** o usuário e a senha de app do Gmail estão no `EmailService.java` e foram versionados. Revogue essa senha de app, gere outra e passe a lê-la de variável de ambiente.
- **Endpoint sem autenticação:** qualquer um que alcance a porta `3333` pode criar usuários e disparar e-mails. Hoje o serviço depende de ficar acessível só para o `web-data-viz`.
- **CORS aberto:** `@CrossOrigin(origins = "*")` no controller.
- **Token gerado com `java.util.Random`:** o token é uma credencial de acesso e deve vir de `SecureRandom`.
- **Token sem expiração:** não há data de geração nem validade, e não há como invalidar um token antigo.
- **Senha do banco e e-mail no `application.properties`:** o arquivo está versionado com valores de desenvolvimento; use variáveis de ambiente.

**Funcionamento**

- **Erro de e-mail silencioso:** falha no envio só é impressa no console, sem desfazer o usuário gravado e sem avisar o chamador (resposta `200`).
- **Usuário pendente já nasce ativo:** o serviço não define `ativo`, e a coluna tem padrão `TRUE`. O plano B do `web-data-viz` cria o usuário pendente com `ativo = 0`. Vale alinhar os dois.
- **Empresa fixa:** `fk_empresa_fornecedora` está sempre `1` no `UsuarioService`.
- **Sem Bean Validation:** `@NotBlank` e `@Email` não são aplicados ao `UsuarioRequest`.
- **Sem tratamento de e-mail duplicado** neste serviço (a conferência é feita pelo `web-data-viz`).
- **Endereço do serviço fixo no chamador:** o `web-data-viz` usa `http://localhost:3333`, o que não funciona com os dois em containers separados.
- **`UsuarioRequest` com nome `gestor_id`:** foge da convenção Java (`gestorId`). Mudar exige mudar o `web-data-viz` junto.
- **`UsuarioService.saveUser()`** é público e não é usado pelo fluxo atual.
- **Import indevido** no `UsuarioController`: `org.apache.catalina.User`, sem uso.
- **Dependência repetida:** o `pom.xml` declara `spring-boot-starter-web` e `spring-boot-starter-webmvc`.
- **`EXPOSE 8082` no Dockerfile** não bate com `server.port=3333`.
- **Sem testes automatizados** além do teste de contexto gerado pelo Spring.
- **Sem endpoint de confirmação aqui:** a confirmação do token existe, mas no `web-data-viz` (`POST /usuarios/cadastrar`).

**Ideias de evolução**

- Mover as credenciais do SMTP para variáveis de ambiente e usar o `JavaMailSender` com `spring.mail.*`.
- Trocar `Random` por `SecureRandom` e guardar a data de geração do token, com validade.
- Proteger o endpoint com um segredo compartilhado com o `web-data-viz` e restringir o CORS.
- Devolver status de erro (por exemplo `502`) quando o e-mail não puder ser enviado, ou enviar de forma assíncrona com nova tentativa.
- Tornar o endereço deste serviço configurável no `web-data-viz`.

---

## 12. Repositórios relacionados

| Repositório | Papel |
|---|---|
| [web-data-viz](https://github.com/Grupo-9-Projeto/web-data-viz) | Back-end que chama este serviço e valida o token no cadastro |
| [site-institucional](https://github.com/Grupo-9-Projeto/site-institucional) | Front-end com a tela de cadastro (e fonte da logo usada no e-mail) |
| [java-jira](https://github.com/Grupo-9-Projeto/java-jira) | Alertas de hardware e chamados no Jira |
| [monitoring-scripts](https://github.com/Grupo-9-Projeto/monitoring-scripts) | Coleta as métricas e roda o ETL |
| `database-scripts` | Scripts SQL do banco `argos_db` |
