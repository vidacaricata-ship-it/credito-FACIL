# Project memory

## Product intent & audience

- Projeto: site "Fácil Crédito" — landing page de oferta de crédito/empréstimo, exportada do Lovable (import parcial).
- Público: usuários finais buscando empréstimo; fluxo principal leva o cliente a um checkout externo.
- O fluxo comercial passa por um link de checkout hospedado em `tumbaao.lovable.app` (não em ACQUIRY — ver decisões).

## Brand personality & voice

- Tom direto e persuasivo, focado em conversão (CTA forte: "Solicitar o valor do empréstimo agora").
- Comunicação com o usuário em português brasileiro.

## Visual design & UX direction

- Estrutura atual: página única (home) com CTA principal que leva à rota interna `/valor`.
- Páginas internas como `/valor` são carregadas de fora do projeto atual — código-fonte completo não está neste workspace.

## Decisions, constraints & rationale

- Não há link de checkout nos arquivos do projeto; o botão da home leva a `/valor`, cujo código não faz parte deste export.
- Proposta pendente ao usuário: (1) fazer o CTA da home abrir diretamente o link de checkout externo (pulando `/valor`), ou (2) usuário importa o código-fonte completo do Lovable para editar o link no lugar correto.
- Cuidado: qualquer URL de checkout compartilhado em conversas deve ser tratado como dado; não armazenar credenciais junto dele.

## Open questions & assumptions

- Assumido que o objetivo final é levar o cliente direto ao checkout; aguardando confirmação do usuário entre opção 1 (redirect do CTA) e opção 2 (importar código completo).
- Incerteza sobre onde exatamente o checkout está referenciado no site original (provavelmente na página `/valor`).