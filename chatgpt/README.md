# Integração ChatGPT — Boring Marketing Skills

Fonte original: https://github.com/boringmarketer/boring-marketing-skills (MIT). Base inicial: v4.1.1, commit bd5aaedab44368d76326d98d488697158b886679.

## Arquitetura
- main: espelho do projeto original; contém todas as 32 skills, testes, agentes e automações.
- chatgpt-integration: branch de integração; contém a versão adaptada de start-here, audience-research e keyword-research em chatgpt/skills/.
- ChatGPT: executar as skills pessoais instaladas. A atualização do fork não altera as instalações automaticamente.

## Atualização controlada, sob demanda
1. Verificar mudanças no upstream e sincronizar main pelo GitHub, preservando as mudanças locais em chatgpt-integration.
2. Incorporar main na branch de integração, comparar mudanças upstream nas três skills e nas dependências compartilhadas.
3. Revisar diferenças e segurança; preservar compatibilidade, referências, idioma e roteamento apenas para skills disponíveis; testar scripts e validações.
4. Atualizar chatgpt/skills/ e publicar uma versão revisada. Aplicar a versão revisada às skills pessoais do ChatGPT usando o mecanismo de atualização de skills autorizado; verificar cada save. Nunca sobrescrever preferências ou dados de outros projetos.
5. Testar uma pesquisa real e registrar o que foi validado. Não confundir versão publicada com instalação atualizada.

O diretório é público: não salvar dados de avatar privados de clientes, credenciais, API keys, memórias de conversas ou artefatos proprietários aqui. A memória de negócios deve ficar em espaço privado e autorizado. Não há sincronização automática, agendamento nem API paga configurados nesta versão. As demais 29 skills permanecem no projeto original e não são instaladas automaticamente.
