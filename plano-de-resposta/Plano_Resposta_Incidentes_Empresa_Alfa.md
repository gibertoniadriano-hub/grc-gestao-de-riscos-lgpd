# Plano de Resposta a Incidentes – Empresa Alfa

Versão 1.2 (minuta) · 22/12/2026 · Adriano Miller Aparecido Gibertoni Mauro

> **Dados fictícios.** Versão de portfólio: o nome da empresa e qualquer informação identificável foram substituídos. Os campos de nomes e contatos ficam em branco de propósito.

Este plano define como a Empresa Alfa detecta, contém, comunica e aprende com incidentes de segurança da informação. Ele trata o risco **R09 – Ausência de procedimento formal de resposta a incidentes** da Matriz de Riscos (pontuação 16, Alto) e se apoia no inventário de ativos A01 a A12.

## 1. Objetivo e escopo

**Objetivo:** reduzir o dano de qualquer incidente, garantir que ninguém improvise sob pressão e cumprir a LGPD e o Regulamento de Comunicação de Incidente de Segurança da ANPD (Resolução CD/ANPD nº 15/2024).

**Escopo:** todos os ativos do inventário da Matriz de Riscos:

- documentos pessoais e civis de clientes e famílias (A01), dados financeiros e de pagamento (A02), contratos e procurações (A03) e dados de advogados parceiros (A04);
- CRM (A05), Google Drive e formulários (A06);
- notebooks e celulares corporativos (A07, A08) e a rede Wi-Fi (A09);
- documentos físicos (A10) e acessos de advogados parceiros (A11).

**O que é um incidente:** qualquer evento, confirmado ou suspeito, que comprometa a confidencialidade, a integridade ou a disponibilidade dessas informações. Exemplos: documento enviado à família errada, conta do Drive invadida, notebook roubado, arquivos sequestrados por ransomware, pasta de cliente apagada sem backup, acesso de ex-parceiro ainda ativo.

**Regra de ouro:** na dúvida, trate como incidente e avise o Coordenador de Resposta. Um alarme falso custa minutos; um incidente escondido pode custar o prazo legal de comunicação.

**Atenção especial:** a Empresa Alfa trata dados financeiros (A02) e documentos de famílias que incluem **crianças, adolescentes e idosos** (certidões de nascimento e casamento). Pela Resolução CD/ANPD nº 15/2024, esses dados estão entre os critérios de risco ou dano relevante. Mas a presença deles, sozinha, não obriga a comunicar: a obrigação só existe se o incidente também puder afetar significativamente os interesses e direitos dos titulares (seção 6).

### Papel da Empresa Alfa perante a LGPD

A Empresa Alfa pode ser controladora numa operação e operadora em outra. O papel depende de quem decide as finalidades e os meios de cada tratamento, e não do nome que aparece no contrato ([Guia de Agentes de Tratamento da ANPD](https://www.gov.br/anpd/pt-br/assuntos/noticias/nova-versao-do-guia-dos-agentes-de-tratamento)). O quadro abaixo é uma hipótese de trabalho, a ser validada pela assessoria jurídica.

| Operação de tratamento | Papel provável da Empresa Alfa | O que isso muda num incidente |
| --- | --- | --- |
| Receber, organizar e usar documentos de clientes e famílias | Controladora: decide para que e como os dados são usados | A Empresa Alfa avalia o risco e, se for o caso, comunica a ANPD e os titulares |
| Usar Google Workspace e o CRM | Controladora; os fornecedores atuam como operadores | O fornecedor avisa a Empresa Alfa; a Empresa Alfa avalia e decide sobre a comunicação |
| Compartilhar pastas com advogados parceiros | A definir em cada contrato: o parceiro pode ser operador da Empresa Alfa ou controlador na sua atuação jurídica | O contrato define quem comunica; em qualquer caso, o parceiro avisa a Empresa Alfa em até 24 horas |
| Prestar serviço a outra empresa que define a finalidade dos dados (se ocorrer) | Operadora | A Empresa Alfa avisa o controlador sem demora e apoia a apuração; a comunicação à ANPD cabe ao controlador |

A validar com a assessoria jurídica: o enquadramento de cada operação; se a Empresa Alfa se enquadra como agente de pequeno porte; a necessidade de indicar formalmente o encarregado; e a estrutura do canal de atendimento aos titulares.

## 2. Papéis e responsabilidades

Uma pessoa coordena e os sócios decidem: quem identifica um incidente não precisa resolvê-lo sozinho, só avisar na hora.

| Papel | Quem | Responsabilidades |
| --- | --- | --- |
| Coordenador de Resposta | Responsável de Segurança (administrador designado) | Recebe os alertas, classifica a severidade, conduz contenção e recuperação, mantém o registro do incidente e as evidências |
| Comitê de decisão | Sócios | Aprovam medidas de impacto (desligar sistemas, acionar fornecedores pagos), decidem e assinam as comunicações à ANPD e aos titulares |
| Encarregado de dados (DPO) | \[definir\] | Avalia se o incidente é de risco ou dano relevante e faz a comunicação à ANPD. Se a Empresa Alfa se enquadrar como agente de pequeno porte, a indicação pode ser dispensada, mas o canal com os titulares é obrigatório: confirmar o enquadramento |
| Atendimento | Equipe de atendimento | Primeiro contato com clientes; reporta imediatamente qualquer suspeita (ex.: cliente que recebeu documento de outra família) e segue o roteiro de comunicação aprovado |
| Assessoria jurídica | \[advogado de confiança\] | Orienta sobre obrigações legais, contratos e preservação de provas |
| Fornecedores | Google Workspace, fornecedor do CRM | Suporte técnico, recuperação de dados e registros de acesso (logs) |
| Advogados parceiros | Cada parceiro com acesso ao Drive | Avisar a Empresa Alfa sem demora injustificada, no máximo em 24 horas, de qualquer suspeita envolvendo pastas de clientes; preservar evidências e cooperar na investigação (cláusulas abaixo, risco R17) |

**Substituto:** se o Coordenador de Resposta não estiver disponível, um dos sócios assume o papel. Nenhum incidente fica parado por ausência de uma pessoa.

Os contatos de cada papel ficam no anexo (seção 9) e devem estar acessíveis **fora** dos sistemas da empresa (impressos e no celular), porque o incidente pode ser justamente a perda do Drive ou do e-mail.

### Cláusulas mínimas no contrato com advogados parceiros

A regra das 24 horas só vale se estiver no contrato. Cada contrato com parceiro que acessa dados de clientes deve prever:

1. Obrigação de informar à Empresa Alfa qualquer incidente sem demora injustificada.
2. Prazo operacional máximo de 24 horas para essa comunicação.
3. Preservação de evidências (registros, mensagens, equipamentos) até o encerramento da apuração.
4. Cooperação na investigação, com acesso às informações necessárias.
5. Apoio para identificar os titulares e os dados afetados.
6. Regras para eliminação ou devolução de cópias ao fim do caso ou do contrato.

O contrato também deve registrar o papel de cada parte perante a LGPD (seção 1), porque é isso que define quem comunica a ANPD e os titulares.

## 3. Classificação de severidade

A severidade define a velocidade da resposta e quem precisa ser envolvido. Ela usa as mesmas quatro cores da Matriz de Riscos. Os tempos de reação são metas internas da Empresa Alfa, não prazos legais.

| Severidade | Critério | Exemplos | Iniciar a resposta | Envolver |
| --- | --- | --- | --- | --- |
| Crítica | Exposição confirmada (dado aberto ou baixado por terceiro) envolvendo crianças, documentos de identidade, dados financeiros ou mais de uma família; dados perdidos sem backup; ou operação parada | Ransomware; conta do Drive invadida com acesso a pastas de famílias; perda do Drive sem backup; certidões de crianças ou passaporte abertos por outra família | Imediatamente | Coordenador, sócios, encarregado e assessoria jurídica |
| Alta | Exposição provável, ainda sem confirmação de acesso, ou exposição confirmada de dados de menor gravidade; ou sistema importante indisponível | Documento enviado à família errada, sem confirmação de que foi aberto; notebook roubado; acesso de ex-parceiro usado após o encerramento do caso | Em até 4 horas | Coordenador, sócios e encarregado |
| Média | Falha de segurança sem indício de exposição de dados | Clique em link de phishing sem digitação de senha; acesso de ex-parceiro ativo, mas sem uso; CRM fora do ar por algumas horas | No mesmo dia útil | Coordenador |
| Baixa | Evento sem impacto em dados ou na operação | E-mail de phishing recebido e reportado; tentativa de login bloqueada pelo 2FA | Em até 2 dias úteis | Coordenador (registro apenas) |

**Regras de classificação:**

1. Na dúvida entre dois níveis, use o **mais alto**. Rebaixar depois é simples; perder tempo no início, não.
2. A severidade pode mudar durante a investigação: um phishing de severidade Baixa vira Crítica se a senha foi digitada e a conta acessada.
3. Todo incidente, de qualquer severidade, entra no **registro de incidentes** (seção 7), inclusive os que não forem comunicados à ANPD.

**Severidade não é decisão jurídica.** A severidade mede a urgência operacional. Um incidente Alto ou Crítico dispara a avaliação urgente de comunicação, mas quem decide se a comunicação à ANPD e aos titulares é obrigatória é a avaliação de risco ou dano relevante (seção 6), não a cor da tabela.

## 4. Fluxo de resposta

Todo incidente percorre as mesmas fases; quando há dados pessoais envolvidos, a avaliação de comunicação começa logo após a classificação, sem esperar o fim da contenção, porque o prazo legal já está correndo.

![Fluxo de resposta: dados pessoais afetados abrem uma avaliação em duas etapas, em paralelo à resposta](../imagens/fluxo-de-resposta.png)

| Fase | O que acontece | Saída |
| --- | --- | --- |
| 0. Preparação | Treinamento, simulados, backups testados, contatos atualizados (seção 8) | Equipe pronta antes do incidente |
| 1. Detectar | Qualquer pessoa que notar algo estranho avisa o Coordenador na hora, por telefone ou mensagem, e anota o horário | Registro aberto (Anexo A) |
| 2. Classificar | O Coordenador confirma se é incidente, define a severidade e verifica se há dados pessoais afetados | Severidade e equipe acionada |
| 3. Conter | Impedir que o dano aumente, seguindo o playbook do cenário | Ameaça isolada |
| 4. Investigar e avaliar o impacto | Identificar a origem; quais sistemas e pastas foram afetados; categorias e quantidade de titulares; se houve acesso, cópia, alteração ou exclusão de dados; se o incidente continua ativo | Informações para a decisão sobre comunicação |
| 5. Recuperar | Eliminar a causa (senha trocada, acesso revogado, falha corrigida) e restaurar o funcionamento normal | Operação restabelecida |
| 6. Lições aprendidas | Reunião de encerramento e atualização da Matriz de Riscos e deste plano | Ações de melhoria |

Na Empresa Alfa, a fase 4 conta pessoas, não arquivos: um único compartilhamento indevido pode expor documentos de vários membros da mesma família. **Em paralelo, se houver dados pessoais:** o encarregado e os sócios, com a assessoria jurídica, avaliam se o incidente pode acarretar risco ou dano relevante. Se sim, comunicam a ANPD e os titulares no prazo (seção 6). Se não, registram a avaliação e a justificativa para não comunicar (seção 7).

## 5. Playbooks por cenário

Cada playbook é o roteiro dos primeiros passos para um tipo de incidente previsto na Matriz de Riscos. Ele não substitui o fluxo geral (seção 4): apenas detalha a contenção e a recuperação. Em todos, o último passo é avaliar a comunicação (seção 6) e registrar (seção 7).

### P1 – Conta do Google ou do CRM comprometida (riscos R02 e R16)

Sinais: login não reconhecido, alerta de segurança do Google, e-mails enviados que ninguém escreveu, arquivos compartilhados sem motivo.

1. A partir de **outro aparelho**, troque a senha e encerre todas as sessões ativas da conta.
2. Revise os métodos de verificação em duas etapas e de recuperação: o invasor pode ter cadastrado um telefone ou e-mail próprio.
3. Procure **regras de encaminhamento automático** criadas no e-mail. É um truque comum para continuar recebendo cópias depois de perder o acesso.
4. Revise a atividade recente do Drive: arquivos abertos, baixados ou compartilhados no período suspeito.
5. Se a conta tinha acesso a pastas de famílias, trate como severidade **Crítica**.

### P2 – Ransomware: arquivos criptografados ou pedido de resgate (risco R05)

1. **Desconecte** o equipamento da rede (cabo e Wi-Fi), mas **não desligue**: desligar pode destruir evidências na memória.
2. **Pause a sincronização** do Google Drive nos computadores: arquivos criptografados podem ser sincronizados e substituir as versões boas na nuvem.
3. Fotografe a tela com o pedido de resgate e anote o horário (evidência).
4. **Não pague resgate** nem negocie sem decisão dos sócios e orientação jurídica. Pagar não garante a devolução dos dados.
5. Verifique se existe backup limpo e testado; se existir, restaure a partir dele. Hoje, a falta de backup independente do Drive (risco R03, o único Crítico da matriz) é o ponto fraco deste cenário: sem ele, siga o P6.
6. Troque as senhas de todas as contas usadas no equipamento afetado.

### P3 – Documento enviado ou compartilhado com a pessoa errada (riscos R01, R08 e R15)

1. Capture a tela do compartilhamento e da atividade (leva 1 minuto) e, em seguida, remova o compartilhamento ou o link; se foi por e-mail, tente cancelar o envio. Confira se o link era “qualquer pessoa com o link”.
2. Contate o destinatário, pergunte se ele repassou o material a alguém e peça que ele, e quem recebeu, apague, não repasse e **confirme por escrito**.
3. Identifique exatamente quais dados e de quantas pessoas foram expostos (ex.: certidão de um menor, comprovante de renda). Confirme na atividade do Drive quem abriu ou baixou: relato não é prova.
4. Corrija a causa: permissão de pasta errada, formulário mal configurado ou falta de conferência antes do envio.

### P4 – Perda ou roubo de notebook ou celular (riscos R04 e R19)

1. **Bloqueie o aparelho remotamente e encerre os acessos:** essa é a prioridade. Antes de usar o apagamento remoto, avalie com o suporte técnico e a assessoria jurídica se é preciso preservar evidências, para não comprometer a investigação sem necessidade.
2. Troque as senhas e encerre as sessões das contas usadas no aparelho (Google, CRM, e-mail, WhatsApp).
3. Registre boletim de ocorrência em caso de roubo ou furto.
4. Confirme se a **criptografia de disco** estava ativa. Com ela, o risco de exposição cai muito, e isso pesa na decisão de comunicar a ANPD: guarde a evidência.

### P5 – Acesso indevido de parceiro, ex-parceiro ou ex-colaborador (riscos R06, R07 e R20)

1. Revogue o acesso imediatamente, sem esperar o fim do prazo de 30 dias.
2. Levante na atividade do Drive quais pastas e arquivos foram abertos ou baixados, e quando.
3. Formalize o contato com o parceiro, peça explicações por escrito e a exclusão de cópias.
4. Revise todos os acessos ativos de parceiros e ex-colaboradores (indicador “Acessos de ex-parceiros ainda ativos”).

### P6 – Perda de dados ou indisponibilidade do Drive ou do CRM (riscos R03, R10 e R11)

1. Verifique a lixeira e o histórico de versões do Drive: arquivos apagados por engano costumam ser recuperáveis por tempo limitado.
2. Acione o suporte do fornecedor (Google Workspace ou CRM) e registre o número do chamado.
3. Ative a contingência: lista de clientes e prazos críticos exportada e guardada fora do sistema.
4. Verifique se existe backup independente válido (existência, integridade e disponibilidade). Se existir, restaure e confira os arquivos. Se não existir, acione imediatamente o fornecedor, avalie as possibilidades de recuperação e registre os dados potencialmente perdidos.
5. Se algum prazo de cliente for afetado, avise o cliente antes do vencimento.

### P7 – Documento físico extraviado (risco R12)

1. Refaça o caminho do documento pelo registro de recebimento e movimentação.
2. Se não for localizado em 24 horas, trate como incidente de severidade **Alta**.
3. Avise o cliente, oriente sobre a segunda via e, para documentos de identidade, sobre o risco de uso indevido.

## 6. Comunicação: ANPD, titulares e partes interessadas

Se o incidente puder causar **risco ou dano relevante** aos titulares, a Empresa Alfa deve comunicar a ANPD e as pessoas afetadas em até **3 dias úteis** contados de quando souber que dados pessoais foram atingidos ([Resolução CD/ANPD nº 15/2024](https://bibliotecadigital.mj.gov.br/bitstream/1/12879/2/RES_ANPD_2024_15.html)). Esta seção é um roteiro operacional; a decisão final deve ter apoio da assessoria jurídica.

### Quando o incidente é de “risco ou dano relevante”

Quando as duas condições aparecem juntas (cumulativamente): o incidente pode afetar significativamente interesses e direitos fundamentais dos titulares (por exemplo, fraude financeira, roubo de identidade, dano à imagem) **e** envolver ao menos um destes critérios (art. 5º):

- dados pessoais sensíveis;
- dados de crianças, adolescentes ou idosos;
- dados financeiros;
- dados de autenticação em sistemas (senhas, códigos);
- dados protegidos por sigilo legal, judicial ou profissional;
- dados em larga escala.

Na Empresa Alfa, documentos de famílias (certidões de menores e idosos) e dados financeiros (A02) atendem a esses critérios. **Mas a presença de um desses dados, sozinha, não torna a comunicação obrigatória:** também é preciso que o incidente possa afetar significativamente os titulares. Como a Empresa Alfa trata esses dados todos os dias, a avaliação é feita caso a caso, com a assessoria jurídica, e sempre registrada. Se a conclusão for não comunicar, o registro traz a justificativa (seção 7).

### Prazos

| O que fazer | Prazo | Contado a partir de |
| --- | --- | --- |
| Comunicar a ANPD (peticionamento eletrônico no SEI!ANPD) | 3 dias úteis | Conhecimento de que o incidente afetou dados pessoais |
| Complementar as informações à ANPD | 20 dias úteis | Data da primeira comunicação |
| Comunicar os titulares afetados | 3 dias úteis | Conhecimento do incidente |
| Declarar à ANPD que os titulares foram comunicados, com os meios usados | 3 dias úteis | Fim do prazo de comunicação aos titulares |
| Guardar o registro do incidente | Mínimo de 5 anos | Data do registro |

**Agente de pequeno porte:** os prazos de comunicação e complementação contam em dobro ([Machado Meyer](https://www.machadomeyer.com.br/inteligencia-juridica/direito-digital-e-protecao-de-dados/anpd-publica-regulamento-de-comunicacao-de-incidente-de-seguranca)). Mesmo que a Empresa Alfa se enquadre, a recomendação é trabalhar com o prazo simples, de 3 dias úteis, e usar o dobro apenas como margem de segurança.

A comunicação à ANPD é feita pelo encarregado ou por representante com poderes para atuar junto à ANPD, e os documentos que comprovam esse vínculo devem ser enviados no mesmo prazo.

### O que dizer aos titulares

A mensagem deve ser em **linguagem simples**, individual sempre que possível (e-mail, telefone, mensagem ou carta, os canais que a Empresa Alfa já usa com o cliente) e conter: quais dados foram afetados; as medidas de segurança adotadas; os riscos e possíveis impactos; os motivos da demora, se houver; o que foi feito para reduzir os efeitos; a data em que a Empresa Alfa tomou conhecimento; e um contato para dúvidas. Incluir recomendações práticas ao titular é considerado boa prática.

**Modelo de mensagem (adaptar a cada caso):**

> Prezado(a) \[nome\], em \[data\], a Empresa Alfa identificou um incidente de segurança que envolveu \[quais documentos ou dados\] de sua família. Assim que soubemos, \[medidas tomadas, ex.: removemos o acesso e solicitamos a exclusão do material\]. O risco possível é \[risco em linguagem simples\]. Recomendamos que você \[orientação prática, ex.: fique atento a contatos que peçam dados pessoais\]. Estamos à disposição pelo \[canal de contato\].

### Outras partes interessadas

- **Polícia:** boletim de ocorrência em casos de roubo, furto, extorsão (ransomware) ou fraude.
- **Advogados parceiros:** avisar quando o incidente envolver pastas ou casos sob responsabilidade deles.
- **Fornecedores:** acionar Google Workspace e o fornecedor do CRM quando o incidente envolver esses sistemas.
- **Imprensa e redes sociais:** apenas os sócios falam em nome da Empresa Alfa; a equipe não comenta o incidente fora da empresa.

## 7. Registro, evidências e cadeia de custódia

Todo incidente, comunicado ou não, é registrado e guardado por no mínimo **5 anos**. Esse registro é a prova de que a Empresa Alfa agiu com diligência, e a ANPD pode pedi-lo.

**O registro deve conter, no mínimo** (art. 10 da Resolução CD/ANPD nº 15/2024):

- data em que a Empresa Alfa tomou conhecimento;
- circunstâncias gerais do incidente;
- natureza e categoria dos dados afetados;
- número de titulares afetados;
- avaliação de risco e possíveis danos;
- medidas de correção e mitigação;
- forma e conteúdo das comunicações feitas à ANPD e aos titulares;
- motivos de não ter comunicado, quando for o caso.

O formulário do anexo (seção 9) já segue essa lista.

**Como guardar evidências:**

1. **Registre tudo com data e hora** desde o primeiro minuto: quem avisou, o que viu, o que foi feito. Um registro feito na hora vale mais do que uma lembrança reconstruída dias depois.
2. **Capturas de tela, não cópias de dados.** Fotografe alertas, pedidos de resgate e telas de atividade, mas **não copie documentos de clientes** para a pasta do incidente. Quando precisar mostrar um dado, mascare-o (ex.: CPF 123.\*\*\*.\*\*\*-45).
3. **Preserve o original.** Não formate, não reinstale e não “limpe” um equipamento atingido antes de decidir, com a assessoria jurídica, se será necessária uma perícia.
4. **Cadeia de custódia simples:** anote quem recolheu cada evidência ou equipamento, onde ficou guardado e quem teve acesso. Em caso de processo, isso sustenta a validade da prova.
5. **Acesso restrito:** a pasta do incidente é confidencial. Têm acesso o Coordenador de Resposta e os sócios e, quando necessário, o encarregado, a assessoria jurídica e o suporte técnico autorizado, sempre pelo princípio da necessidade de acesso. Registre quem recebeu acesso e retire-o ao fim da apuração.

## 8. Testes, treinamento e revisão

Um plano que nunca foi ensaiado falha no primeiro incidente real. Por isso, ele é testado e revisado num ciclo fixo, alinhado à revisão trimestral da Matriz de Riscos.

| Atividade | Como | Frequência | Responsável |
| --- | --- | --- | --- |
| Simulado de mesa | Reunir a equipe por 1 hora e percorrer um cenário (ex.: P3, documento enviado à família errada) passo a passo, sem mexer em sistemas | Semestral | Coordenador de Resposta |
| Treinamento da equipe | Como reconhecer e reportar um incidente, phishing e envio seguro de documentos | Anual e na entrada de cada novo colaborador | Coordenador de Resposta |
| Teste de restauração | Restaurar uma pasta do backup e conferir os arquivos | Trimestral | Coordenador de Resposta |
| Revisão de contatos | Conferir se telefones e e-mails do anexo estão corretos | Trimestral | Coordenador de Resposta |
| Revisão do plano | Atualizar o plano e os playbooks | Anual e após todo incidente Alto ou Crítico | Sócios |

**Lições aprendidas:** em até 15 dias após o encerramento de um incidente Alto ou Crítico, a equipe se reúne e responde a quatro perguntas: o que aconteceu, o que funcionou, o que falhou e o que muda. As mudanças viram ações no Plano de Tratamento da Matriz de Riscos.

**Indicadores** (aba Indicadores da Matriz de Riscos):

- *Incidentes registrados e tratados* (KPI, meta de 100%);
- *Incidentes de acesso indevido* (KRI, meta de 0);
- *Testes de restauração realizados* (KPI, meta de 100%).

Sugestão de indicador novo: **tempo entre a detecção e o início da contenção**, comparado com as metas da seção 3.

**Primeiro ensaio (22/12/2026):** ensaio de mesa individual do cenário P3, documentos enviados à família errada, registrado como SIM-2026-01 e SIM-2026-02 no Registro de Incidentes. A estrutura do plano guiou todas as decisões. O ensaio gerou quatro ajustes: critérios de Alta e Crítica, passos do P3, alerta do Registro para a declaração e o complemento à ANPD, e a designação do encarregado como pendência. Ainda falta o simulado com a equipe.

**Com este plano aprovado e o primeiro simulado realizado, o risco R09 pode ter a probabilidade reavaliada na próxima revisão da matriz.**

## 9. Anexos

### Anexo A – Formulário de registro de incidente

Um formulário por incidente, preenchido pelo Coordenador de Resposta desde a detecção. Os campos seguem o art. 10 da Resolução CD/ANPD nº 15/2024. Nunca inclua dados reais de clientes: descreva categorias e quantidades.

**Onde preencher:** no [Registro de Incidentes](../registro-de-incidentes/Registro_Incidentes_Empresa_Alfa.xlsx), uma linha por incidente. A planilha segue estes campos, calcula os prazos em dias úteis e aponta o que falta. A tabela abaixo serve como referência dos campos e como formulário em papel se os sistemas estiverem fora do ar.

| Campo | Preenchimento |
| --- | --- |
| Número do incidente | INC-AAAA-NN (ex.: INC-2027-01) |
| Data e hora da detecção |  |
| Data e hora em que a Empresa Alfa soube que dados pessoais foram afetados | (início da contagem dos prazos legais) |
| Quem identificou e como |  |
| Descrição e causa provável |  |
| Ativos e riscos relacionados | Ex.: A06 Google Drive; R01 |
| Severidade | Crítica / Alta / Média / Baixa |
| Natureza e categoria dos dados afetados | Ex.: certidões de nascimento; dados financeiros |
| Número de titulares afetados (indicar crianças, adolescentes e idosos) |  |
| Avaliação de risco e possíveis danos | É de risco ou dano relevante? Sim / Não, e por quê |
| Papel da Empresa Alfa na operação afetada | Controladora / operadora (seção 1); se operadora, data em que o controlador foi avisado |
| Medidas de contenção, correção e mitigação |  |
| Comunicação à ANPD | Data, protocolo e conteúdo, ou motivo de não comunicar |
| Comunicação aos titulares | Data, meio utilizado e conteúdo |
| Evidências guardadas e onde |  |
| Data de encerramento |  |
| Lições aprendidas e ações geradas | Incluir no Plano de Tratamento da Matriz de Riscos |

### Anexo B – Lista de contatos

Manter impressa e no celular dos responsáveis. Revisar a cada trimestre.

| Papel | Nome | Telefone | E-mail | Substituto |
| --- | --- | --- | --- | --- |
| Coordenador de Resposta |  |  |  |  |
| Sócio 1 |  |  |  |  |
| Sócio 2 |  |  |  |  |
| Sócio 3 |  |  |  |  |
| Encarregado de dados (DPO) |  |  |  |  |
| Assessoria jurídica |  |  |  |  |
| Suporte Google Workspace |  |  |  |  |
| Suporte do fornecedor do CRM |  |  |  |  |
| Seguradora (se houver seguro cibernético) |  |  |  |  |
| ANPD | Canal indicado na página de Comunicação de Incidente de Segurança da ANPD (gov.br/anpd); hoje, peticionamento eletrônico no SEI!ANPD |  |  |  |

### Anexo C – Controle do documento

| Versão | Data | Alteração | Aprovado por |
| --- | --- | --- | --- |
| 1.0 | 22/12/2026 | Primeira versão, elaborada a partir da Matriz de Riscos v1.1 |  |
| 1.1 | 22/12/2026 | Minuta revisada: decisão de comunicação em duas etapas, fase de investigação, papel da Empresa Alfa perante a LGPD, cláusulas com parceiros, preservação de evidências no P4, P6 sem pressupor backup e acesso ao registro |  |
| 1.2 | 22/12/2026 | Ajustes após o primeiro ensaio de mesa: critérios de severidade Alta e Crítica, passos do P3 (evidência antes de revogar, tipo de link, repasses do destinatário, atividade do Drive) e registro do ensaio na seção 8 |  |

## Fontes

- [Resolução CD/ANPD nº 15, de 24 de abril de 2024 – Regulamento de Comunicação de Incidente de Segurança (texto oficial, Biblioteca Digital do Ministério da Justiça)](https://bibliotecadigital.mj.gov.br/bitstream/1/12879/2/RES_ANPD_2024_15.html): critérios de risco ou dano relevante, prazos, comunicação aos titulares e registro.
- [ANPD – Comunicação de Incidente de Segurança](https://www.gov.br/anpd/pt-br/canais_atendimento/agente-de-tratamento/comunicado-de-incidente-de-seguranca-cis): quem comunica e por qual canal.
- [ANPD – Guia Orientativo para Definições dos Agentes de Tratamento e do Encarregado](https://www.gov.br/anpd/pt-br/assuntos/noticias/nova-versao-do-guia-dos-agentes-de-tratamento): controlador, operador e encarregado.
- [Machado Meyer – ANPD publica regulamento de comunicação de incidente de segurança](https://www.machadomeyer.com.br/inteligencia-juridica/direito-digital-e-protecao-de-dados/anpd-publica-regulamento-de-comunicacao-de-incidente-de-seguranca): prazos em dobro para agentes de pequeno porte (fonte secundária; conferir no texto oficial).
- [Matriz de Riscos – Empresa Alfa, versão 1.3](../matriz-de-riscos/Matriz_Riscos_Empresa_Alfa_v1.3.xlsx) (inventário A01–A12, riscos R01–R20, plano de tratamento e indicadores).

Este plano é um documento operacional e não substitui orientação jurídica específica sobre a obrigação de comunicar cada incidente.
