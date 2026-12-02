[README.md](https://github.com/user-attachments/files/35756080/README.md)
# ISAC Conecta — IA 1: Extração

Módulo demonstrativo para identificar anúncios em mensagens exportadas do WhatsApp e extrair tipo, categoria, produto/serviço, preço e contato.

## Arquivos
- `extracao.js`: prompt, validação, chamada ao backend e extração demonstrativa por regras.
- `index.html`: interface local para testar mensagens e arquivos `.txt`, visualizar resultados e exportar JSON/CSV.
- `prompt_v1.txt`: instruções do módulo de extração.
- `testes.md`: casos fictícios e checklist de validação.

## Como testar
Abra `index.html` no navegador ou use Live Server. Teste mensagens individuais e uma exportação `.txt` do WhatsApp. Revise manualmente os resultados.

## Integração com IA
A função `extrairComIA` envia `POST /api/ia/extrair`. O endpoint precisa existir no backend e chamar o provedor de IA. A chave da API deve permanecer no servidor, nunca no navegador. O botão de regras usa heurísticas demonstrativas e não representa uma IA real.

## Limites
Este protótipo não lê o WhatsApp em tempo real e não está conectado ao Supabase. A importação depende de uma exportação `.txt` fornecida pelo usuário.

## Correções nesta entrega
- Normalização de acentos para reconhecer também expressões como `à venda`.
- Proteção no CSV para prefixar valores iniciados por `=` ou `+`, reduzindo o risco de interpretação como fórmula em planilhas.
