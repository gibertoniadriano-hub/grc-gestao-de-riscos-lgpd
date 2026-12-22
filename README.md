# Gestão de riscos e resposta a incidentes – projeto de GRC com foco em LGPD

Projeto prático de **Governança, Risco e Conformidade (GRC)** para uma pequena assessoria internacional que guarda documentos pessoais de clientes e de suas famílias: certidões, passaportes, comprovantes e contratos. O trabalho cobre o ciclo completo:

1. levantamento dos ativos;
2. avaliação de 20 riscos de segurança da informação e proteção de dados;
3. plano de tratamento com indicadores;
4. plano de resposta a incidentes;
5. registro de incidentes alinhado à Resolução CD/ANPD nº 15/2024;
6. um ensaio de mesa que testou o processo e gerou melhorias.

> **Dados fictícios.** O cenário é baseado em um caso real, mas o nome da empresa (**Empresa Alfa**), os responsáveis e qualquer informação identificável foram substituídos. Nenhum dado pessoal real aparece neste repositório.

---

## O que há neste repositório

| Pasta | Conteúdo |
| --- | --- |
| [`matriz-de-riscos/`](matriz-de-riscos/) | `Matriz_Riscos_Empresa_Alfa_v1.3.xlsx`: inventário de ativos, matriz de riscos, mapa de calor, plano de tratamento, indicadores e escalas |
| [`plano-de-resposta/`](plano-de-resposta/Plano_Resposta_Incidentes_Empresa_Alfa.md) | Plano de Resposta a Incidentes v1.2: papéis, severidade, fluxo, 7 playbooks, comunicação à ANPD e aos titulares, testes e anexos |
| [`registro-de-incidentes/`](registro-de-incidentes/) | `Registro_Incidentes_Empresa_Alfa.xlsx`: registro de incidentes com prazos legais calculados em dias úteis e alertas automáticos |
| [`imagens/`](imagens/) | Capturas das planilhas usadas neste README |

---

## 1. Matriz de riscos

![Matriz de riscos](imagens/matriz-de-riscos.png)

### Método

- **Pontuação = Probabilidade (1–5) × Impacto (1–5).** Classificação: Baixo (1–4), Médio (5–9), Alto (10–16) e Crítico (17–25).
- **Dimensão afetada da tríade CID** (Confidencialidade, Integridade, Disponibilidade) em cada risco.
- **Estratégia de tratamento independente da classificação:** mitigar, transferir, aceitar ou evitar. Um risco Crítico pode ser mitigado, e um risco Baixo pode ser aceito formalmente, com registro e aprovação.
- **Situação de cada controle:** evidenciado, informado sem evidência, parcial, não confirmado ou não informado. A matriz separa o que a empresa *declarou* do que foi *comprovado*. Nesta versão, nenhum controle foi auditado, e a planilha deixa isso explícito.
- **Fórmulas e validações:** classificação, prioridade, datas-alvo e indicadores são calculados automaticamente. As notas só aceitam valores de 1 a 5, e os percentuais têm unidade padronizada.

### Resultados

![Mapa de calor](imagens/mapa-de-calor.png)

| Classificação | Riscos |
| --- | --- |
| Crítico | 1 |
| Alto | 12 |
| Médio | 5 |
| Baixo | 2 |
| **Total** | **20** |

Os riscos de maior pontuação:

| ID | Risco | Pontuação | Situação do controle |
| --- | --- | --- | --- |
| R03 | Perda de documentos por ausência de backup independente do Google Drive | 20 (Crítico) | Não confirmado |
| R09 | Ausência de procedimento formal de resposta a incidentes | 16 (Alto) | Parcial |
| R05 | Ataque de ransomware | 15 (Alto) | Informado, sem evidência |

O plano de tratamento traz, para cada risco, uma ação, um responsável, o prazo, a data-alvo, o status, a evidência esperada de conclusão e a recorrência. Ele alimenta dois indicadores automáticos: **ações concluídas** e **riscos Altos ou Críticos sem tratamento concluído**.

---

## 2. Plano de resposta a incidentes

O [plano completo](plano-de-resposta/Plano_Resposta_Incidentes_Empresa_Alfa.md) trata o risco R09 da matriz e define o que fazer desde o primeiro minuto de um incidente:

- **Papéis:** coordenador de resposta, comitê de decisão, encarregado, assessoria jurídica, fornecedores e parceiros, com substituto definido para cada função.
- **Papel da empresa perante a LGPD:** controladora ou operadora, avaliado operação por operação.
- **Severidade em quatro níveis,** com tempos de reação internos e critérios de exposição *provável* × *confirmada*. A severidade mede a urgência; ela não decide sozinha a obrigação legal.
- **Fluxo em 7 fases,** com uma decisão de comunicação em duas etapas:

![Fluxo de resposta](imagens/fluxo-de-resposta.png)

- **7 playbooks,** ligados aos riscos da matriz: conta comprometida, ransomware, envio à pessoa errada, perda ou roubo de aparelho, acesso indevido, perda de dados e documento físico extraviado.
- **Comunicação à ANPD e aos titulares:** prazos, conteúdo obrigatório e modelo de mensagem.
- **Evidências e cadeia de custódia,** testes periódicos e cláusulas mínimas para contratos com parceiros.

---

## 3. Registro de incidentes

![Registro de incidentes](imagens/registro-de-incidentes.png)

O registro tem uma linha por incidente, real ou simulado, com os campos exigidos pelo art. 10 da Resolução CD/ANPD nº 15/2024. Recursos:

- **Prazos legais calculados em dias úteis,** descontando fins de semana e feriados nacionais:
  - **3 dias úteis** para comunicar a ANPD e os titulares;
  - **20 dias úteis** para complementar a comunicação à ANPD;
  - **3 dias úteis** para declarar à ANPD que os titulares foram comunicados.
- **Alerta automático do próximo passo:** "Decidir até 28/12", "Comunicar até…", "Declarar até…", "PRAZO VENCIDO", "Encerrado com pendência ANPD".
- **Justificativa obrigatória** quando a decisão é *não* comunicar. Nem todo incidente com dados pessoais é comunicável: a resolução exige que ele possa afetar significativamente os titulares **e** que envolva um dos critérios do art. 5º.
- **Guarda mínima de 5 anos,** calculada para cada registro.
- **Resumo** que alimenta os indicadores da matriz de riscos, separando incidentes reais de simulados.

---

## 4. Ensaio de mesa (tabletop exercise)

Para testar o [plano de resposta](plano-de-resposta/Plano_Resposta_Incidentes_Empresa_Alfa.md) e o registro, foi conduzido um ensaio de mesa com um cenário fictício: **documentos de uma família enviados por engano a outra família**, por um link do Google Drive.

| Rodada | O que foi testado |
| --- | --- |
| 1 | Detecção, classificação de severidade e primeiras ações de contenção |
| 2 | Acionamento com um sócio ausente e sem encarregado definido; avaliação de risco ou dano relevante |
| 3 | Pressão interna para adiar a comunicação; redação da mensagem aos titulares |
| 4 | Obrigações pendentes com a ANPD, causa raiz, ações corretivas e critérios de encerramento |

**Causa raiz identificada:** a atendente que enviou o link errado foi apenas o gatilho. A causa estava nos controles de compartilhamento: links públicos permitidos, cópia manual de links e nenhuma conferência antes do envio.

**O ensaio encontrou falhas reais no processo, e todas foram corrigidas:**

1. Os critérios de severidade Alta e Crítica eram ambíguos.
2. A falta de um encarregado definido travava decisões.
3. O alerta do registro não acompanhava a declaração nem o complemento à ANPD.

As ações corretivas entraram no plano de tratamento da matriz (versão 1.3). As notas de risco **não** foram alteradas, porque os fatos do cenário são fictícios.

---

## O que este projeto demonstra

- Avaliação e priorização de riscos com critérios explícitos e reproduzíveis
- Distinção entre controle informado e controle comprovado
- Aplicação prática da LGPD e da Resolução CD/ANPD nº 15/2024
- Uso de indicadores (KPI e KRI) para acompanhar o tratamento
- Melhoria contínua: o ensaio gerou correções no plano, na planilha e na matriz
- Planilhas construídas com fórmulas, validações e formatação condicional

## Ferramentas e referências

- Excel e planilhas com fórmulas (`WORKDAY`, `COUNTIFS`, `INDEX/MATCH`, `SUMPRODUCT`)
- [Lei nº 13.709/2018 – LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)
- [Resolução CD/ANPD nº 15/2024 – Regulamento de Comunicação de Incidente de Segurança](https://bibliotecadigital.mj.gov.br/bitstream/1/12879/2/RES_ANPD_2024_15.html)
- [ANPD – Comunicação de Incidente de Segurança](https://www.gov.br/anpd/pt-br/canais_atendimento/agente-de-tratamento/comunicado-de-incidente-de-seguranca-cis)

## Aviso

Projeto de estudo e portfólio. As avaliações são preliminares e não substituem auditoria técnica nem orientação jurídica.

## Autor

**Adriano Miller Aparecido Gibertoni Mauro**: profissional em transição para GRC e segurança da informação, com formação em análise de dados (Excel, Python, Power BI).
