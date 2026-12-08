# FinanceAI

**Integrantes:** João Pedro Pessoa e Pedro Fortunato

MVP acadêmico em um único arquivo HTML, com CSS na tag `<style>` e JavaScript na tag `<script>`. O exemplo recebido usa esse mesmo formato: HTML com JavaScript, não a linguagem Java.

## Como usar

1. Abra `index.html` em um navegador com internet.
2. Registre um gasto manualmente ou use voz/OCR para preencher o formulário. Confira e salve.
3. Para o relatório, cole uma chave de teste do Google AI Studio, autorize o envio e clique em **Gerar relatório**.

## Requisitos implementados

- OCR com Tesseract.js para ler imagem de nota fiscal.
- Speech-to-Text com Web Speech API para registrar gasto por voz.
- Relatório de despesas com a API Gemini.
- Histórico e total salvos no `localStorage` do navegador.
- Tratamento básico de erros, aviso de privacidade, consentimento antes do envio ao Gemini e aviso para revisar resultados.

## Dados e limites

O OCR roda no navegador. Alguns navegadores enviam o áudio para um serviço online de reconhecimento de voz, e a lista de gastos é enviada ao Gemini somente após consentimento. Não inclua CPF, endereço ou dados de cartão. A chave é digitada pelo testador, não fica escrita nem salva no código. Uma chave em uma página publicada pode ser vista por quem acessa o site; use uma chave de teste e revogue-a após a apresentação.

OCR, voz e IA podem errar. O relatório é informativo, não é aconselhamento financeiro. O reconhecimento de voz depende do navegador; Chrome ou Edge costuma ser a opção mais simples para a demonstração.

## Uso de IA no desenvolvimento

Uma ferramenta de IA generativa foi usada como apoio na implementação do projeto, ajudando a criar o HTML, o CSS e o JavaScript, principalmente nas três funcionalidades de IA: OCR, Speech-to-Text e IA generativa (Gemini). A IA foi um apoio, não um substituto: o código foi lido, compreendido, testado e ajustado pela dupla antes da entrega.

### Onde a IA apoiou a implementação

| Funcionalidade | Tecnologia | Apoio da IA no desenvolvimento |

| OCR | Tesseract.js | Estrutura da leitura da imagem da nota fiscal no navegador e do preenchimento do formulário com o texto extraído, para conferência antes de salvar. |
| Speech-to-Text | Web Speech API | Estrutura do reconhecimento de voz em português, do preenchimento do formulário com a fala transcrita e das mensagens de erro (microfone negado, navegador sem suporte). |
| IA generativa | API Gemini | Montagem do prompt com a lista de gastos, da chamada à API com a chave digitada pelo testador, do consentimento antes do envio e da exibição do relatório. |
| Apoio geral | HTML, CSS e JavaScript | Organização do arquivo único, histórico e total no `localStorage`, avisos de privacidade e de revisão dos resultados. |

### Como a dupla testou e validou

Cada funcionalidade foi testada pela dupla no navegador usado na apresentação, incluindo cenários de falha, e só foi considerada pronta depois de validada.

| Funcionalidade | Testes realizados | Critério de validação | Status |

| OCR | Imagem de nota fiscal legível; imagem de baixa qualidade ou sem texto. | O texto lido aparece para conferência e edição; imagem ilegível gera mensagem de erro sem travar a página. | ✅ Validado |
| Speech-to-Text | Fala de um gasto simples (ex.: descrição e valor); permissão do microfone negada; navegador sem suporte. | A fala transcrita preenche o formulário para revisão; os erros são exibidos de forma clara. | ✅ Validado |
| Relatório com Gemini | Chave de teste válida com consentimento; envio sem consentimento; chave inválida; histórico vazio. | O relatório é gerado e exibido com o aviso de revisão; sem consentimento, nada é enviado; falhas mostram mensagem de erro. | ✅ Validado |
| Histórico e total | Salvar gastos, recarregar a página e conferir os valores. | Os gastos e o total permanecem salvos e corretos no `localStorage`. | ✅ Validado |



