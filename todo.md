# Evolução do New Date App

- [x] Auditar a implementação atual e separar estado global, componentes de tela e estilos.
- [x] Criar estado global simulado para gerenciar usuário, perfil, preferências, tema, perfis e mensagens.
- [x] Implementar login e signup com validação, upload de foto e redirecionamento ao Explorer.
- [x] Implementar likes, dislikes, super like, match animado e navegação de volta.
- [x] Adicionar seletor hexadecimal de cor na tela Settings e aplicar o tema em tempo real.
- [x] Tornar Settings editável com preferências de gênero e filtros interativos.
- [x] Implementar lista de conversas, envio de mensagem e resposta automática simulada.
- [x] Validar mobile-first, acessibilidade básica, build e fluxos críticos.
- [x] Salvar checkpoint final e entregar a nova versão.

## Conversão para Web App nativo

- [x] Remover hero, texto institucional e painéis de landing page.
- [x] Fazer o shell ocupar 100vw/100vh e iniciar diretamente no app.
- [x] Criar status bar superior nativa e bottom navigation fixa.
- [x] Centralizar o mockup mobile no desktop com fundo neutro.
- [x] Validar os breakpoints mobile e desktop e salvar novo checkpoint.

## Correção do espaço vazio mobile

- [x] Migrar o shell para dynamic viewport height e flex vertical.
- [x] Garantir que conteúdo central e histórico do chat usem flex-1 com overflow-y-auto.
- [x] Fixar bottom nav e composer com safe-area-inset-bottom sem empurrar o conteúdo.
- [x] Validar mobile, teclado virtual simulado e build final.

## Plataforma multiusuário full-stack

- [x] Fazer upgrade do projeto para backend, banco, autenticação e storage.
- [x] Modelar usuários, personagens, fotos, likes, matches e mensagens.
- [x] Implementar procedimentos protegidos e regras de acesso por usuário.
- [x] Criar dashboard de personagens com CRUD sem limite rígido e personagem ativo.
- [x] Conectar Explorer a personagens de outros usuários e persistir likes/matches.
- [x] Persistir conversas e mensagens com atualização periódica/notificação visual.
- [x] Preservar tema, UI mobile-only e validar build, segurança e responsividade.

## Gaps encontrados na validação full-stack

- [x] Vincular o feedback do Explorer ao retorno real de interactions.react e exigir personagem ativo.
- [x] Implementar lista real de matches no Chat com seleção de conversa ativa e badge dinâmico.
- [x] Adicionar estados de erro e vazio para ausência de personagem, matches e falhas de persistência.

## Ajustes finais de consistência

- [x] Inicializar e usar a conversa selecionada de forma consistente no Chat.
- [x] Exibir feedback visual para falhas de envio, exclusão, ativação e salvamento.
- [x] Mostrar estado proativo no Explorer quando não houver personagem ativo.

## Feedback final de mutations

- [x] Adicionar feedback visual de erro/sucesso para exclusão e ativação de personagem.
- [x] Unificar notice local das mutations críticas no dashboard.
