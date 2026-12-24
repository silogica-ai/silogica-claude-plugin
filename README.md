# Silógica

Seu ERP dentro da IA que você já usa. Este plugin conecta o Claude ao Silógica: você pergunta em português, e a resposta vem do seu sistema, com as permissões do seu usuário.

*Connects Claude to Silógica, a Brazilian ERP. It bundles the remote Silógica MCP server (OAuth sign-in) and one skill that teaches Claude how to use it. A Silógica customer account is required.*

## O que você precisa

- Ser cliente da Silógica, com um usuário ativo.
- Ter a opção "Pode conectar assistentes por MCP" marcada no seu usuário. O administrador do Silógica na sua empresa faz isso no cadastro de usuários.
- Ter as funções liberadas para o seu grupo, na aba Assistente do cadastro de grupos de acesso. O que não foi liberado não aparece para o Claude.

## Como conectar

1. Instale o plugin.
2. Conecte o Silógica. No Claude Code, use `/mcp` e escolha `silogica`.
3. Entre com o seu usuário do Silógica e autorize o acesso. O Claude recebe uma autorização, nunca a sua senha.

## Exemplos

- "Quanto temos disponível desse produto, e quanto já está reservado? Separe por armazém."
- "O que ainda está para chegar dos pedidos de compra em aberto?"
- "Quais títulos a receber vencem nesta semana?"
- "Monte uma proposta com estes itens e me mande o PDF."

## O que o plugin faz

| Parte | Função |
| --- | --- |
| Conector `silogica` | Liga o Claude a `https://mcp.silogica.ai/mcp` |
| Skill `/silogica:erp` | Orienta o Claude a conferir o sistema em uso, pedir o seu OK antes de gravar e explicar uma recusa por permissão |

O plugin não instala programas nem executa código no seu computador.

## Segurança e dados

- Cada chamada passa pelas permissões do seu usuário no Silógica.
- As chamadas ficam registradas no Silógica.
- Um usuário desativado perde o acesso na chamada seguinte.
- O plugin só se comunica com o servidor da Silógica. Os dados que você consulta passam a fazer parte da sua conversa no Claude.

Política de privacidade: https://silogica.com.br/privacidade/

## Problemas comuns

| O que acontece | O que fazer |
| --- | --- |
| O login é recusado | Peça ao administrador para marcar "Pode conectar assistentes por MCP" no seu usuário |
| O Claude diz que não tem uma função | Pergunte "o que falta para eu usar essa função?" e leve a resposta ao administrador |
| O acesso expirou | Desconecte e conecte o Silógica de novo |

## Suporte

Clientes: https://portal.silogica.ai. Outros contatos: comercial@silogica.com.br.

## Licença

O conteúdo deste repositório usa a licença [MIT](LICENSE). O ERP Silógica e o servidor não fazem parte dela.
