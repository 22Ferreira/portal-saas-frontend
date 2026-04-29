# Portal SaaS — Frontend

Interface do portal central de acesso, responsável por toda a experiência visual do usuário — da tela de login ao dashboard de aplicações.

---

## Visão Geral

O frontend é a camada que o usuário vê e interage. Ele consome as informações fornecidas pelo backend e pela autenticação, e apresenta tudo de forma unificada — independentemente de quantas aplicações existam no ecossistema.

```
Usuário → Frontend → Autenticação → Backend → Aplicações
```

O frontend não armazena dados sensíveis nem toma decisões de acesso. Ele apenas exibe o que o usuário tem permissão de ver.

---

## Responsabilidades

- Apresentar a tela de login personalizada com a identidade visual do portal
- Manter a sessão do usuário ativa enquanto ele navega
- Exibir o dashboard com as aplicações disponíveis para aquele usuário
- Redirecionar para as aplicações sem solicitar novo login
- Exibir o perfil do usuário com seus dados e permissões
- Oferecer a área administrativa para quem tem permissão

---

## Telas e Fluxos

### Login

O usuário chega ao portal e vê a tela de login com a cara do produto — não uma tela genérica de autenticação. Ao entrar com suas credenciais, é redirecionado automaticamente para o dashboard.

Caso a sessão ainda esteja ativa de um acesso anterior, o usuário é direcionado direto ao dashboard, sem precisar logar novamente.

### Dashboard

Painel principal após o login. Exibe apenas as aplicações que aquele usuário tem acesso, organizadas de forma clara. Ao clicar em uma aplicação, o usuário é levado diretamente para ela — a sessão já está válida.

### Perfil

Tela com os dados do usuário: nome, empresa e nível de acesso. Serve para consulta e para o usuário entender suas permissões dentro do portal.

### Administração

Área restrita para administradores. Permite:

- Cadastrar e editar empresas
- Gerenciar usuários e seus níveis de acesso
- Controlar quais aplicações cada empresa pode acessar
- Visualizar registros de auditoria

Usuários sem permissão de administrador não enxergam nem conseguem acessar esta área.

---

## Comportamento de Sessão

- A sessão é iniciada após o login e mantida enquanto o usuário estiver ativo
- Sessões expiram automaticamente após período de inatividade
- Ao expirar, o usuário é redirecionado para a tela de login
- O logout encerra a sessão em todas as aplicações ao mesmo tempo

---

## Comunicação com o Backend

O frontend consome a API do backend para:

- Buscar a lista de aplicações disponíveis para o usuário
- Carregar dados de perfil complementares
- Realizar ações administrativas (criar empresa, alterar acessos, etc.)
- Consultar registros de auditoria

Toda comunicação é feita com a identidade do usuário logado. O frontend nunca acessa dados de outros usuários ou empresas.

---

## Identidade Visual

A tela de login e todas as telas do portal seguem a identidade visual definida pelo time. O tema é aplicado de forma consistente em todas as telas, incluindo as telas de autenticação — que são personalizadas para parecerem parte do produto.

---

## Roadmap

### Fase 1 — Autenticação
- [ ] Tela de login com identidade visual do portal
- [ ] Fluxo de logout
- [ ] Redirecionamento automático quando sessão está ativa

### Fase 2 — Portal funcional
- [ ] Dashboard com lista de aplicações
- [ ] Tela de perfil do usuário
- [ ] Redirecionamento para aplicações sem novo login

### Fase 3 — Administração
- [ ] Tela de gerenciamento de empresas
- [ ] Tela de gerenciamento de usuários
- [ ] Controle de acessos por empresa

### Fase 4 — Experiência completa
- [ ] Visualização de logs de auditoria
- [ ] Notificações de acesso
- [ ] Melhorias de usabilidade e acessibilidade

---

## Padrões de Contribuição

- Commits semânticos: `feat:`, `fix:`, `chore:`, `docs:`
- Branches: `feature/nome`, `fix/nome`
- PRs passam por revisão antes do merge
- Variáveis de ambiente nunca vão no repositório

---

## Licença

A definir.
