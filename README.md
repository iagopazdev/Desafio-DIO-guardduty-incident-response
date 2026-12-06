# Prompt para investigação de achado do Amazon GuardDuty

Use este prompt para orientar uma análise estruturada de um achado do Amazon GuardDuty. Substitua os campos entre colchetes antes de enviar os dados ao assistente.

## Dados do achado

| Campo | Informação |
| --- | --- |
| **Tipo** | `[INSIRA O TIPO DO ACHADO, EX: UnauthorizedAccess:EC2/SSHBruteForce]` |
| **Recurso afetado** | `[DESCREVA O RECURSO E A SUB-REDE OU FUNÇÃO]` |
| **Severidade** | `[INSIRA A SEVERIDADE]` |
| **Data e hora** | `[DATA, HORÁRIO E FUSO]` |
| **Descrição do GuardDuty** | `[RESUMO DA DESCRIÇÃO DO ALERTA]` |

## Contexto da investigação

- **Destinatário da resposta:** `[PERFIL DO LEITOR, EX: pessoa de plantão da equipe de infraestrutura com conhecimento básico de Linux e AWS]`
- **Decisão esperada:** `[EX: derrubar o acesso à instância agora ou continuar investigando antes de agir]`
- **Impacto da indisponibilidade:** `[DESCREVA O IMPACTO]`
- **Acessos conhecidos:** `[QUEM ACESSA E POR QUAL ORIGEM OU REDE]`
- **Controles e registros disponíveis:** `[SECURITY GROUPS, LOGS HABILITADOS E MÉTODO DE AUTENTICAÇÃO]`
- **Pontos ainda não verificados:** `[INFORMAÇÕES QUE FALTAM CONFIRMAR]`

## Solicitação ao assistente

Você é um analista de segurança em nuvem. Analise o achado do Amazon GuardDuty usando somente os dados fornecidos acima.

Responda nesta ordem:

1. Explique o que o achado indica em linguagem simples.
2. Liste as hipóteses possíveis, da mais provável para a menos provável.
3. Para cada hipótese, informe:
   - Evidências que a confirmam.
   - Evidências que a descartam.
   - Onde localizar cada evidência no ambiente AWS.
4. Sugira ações de contenção, separando ações reversíveis das irreversíveis.
5. Indique exatamente o que ainda falta verificar para fechar o caso.

## Regras

- Não invente identificadores, endereços IP, números de conta, horários ou regras de segurança.
- Marque como hipótese qualquer conclusão não sustentada pelos dados fornecidos.
- Não declare falso positivo sem identificar a evidência necessária para sustentar essa conclusão.
- Antes de sugerir ação que derrube acesso, apague recurso ou revogue credencial, informe o impacto em uma linha.
- Se faltar informação para concluir uma etapa, declare exatamente qual informação está ausente.
- Antes de responder, pergunte pelos dados necessários que não estejam disponíveis.

## Resposta esperada

- [ ] Resumo claro do achado
- [ ] Hipóteses classificadas por probabilidade
- [ ] Evidências de confirmação e descarte
- [ ] Locais de consulta no AWS
- [ ] Contenção com impacto
- [ ] Lacunas restantes
