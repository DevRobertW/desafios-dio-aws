# Desafio DIO — Do Alerta à Resposta: Investigação de um Achado do Amazon GuardDuty

**Cenário:** simulação fictícia de tentativas de força bruta por SSH contra uma instância Amazon EC2.  
**Tipo de achado:** `UnauthorizedAccess:EC2/SSHBruteForce`

> **Aviso:** todos os dados deste exercício são fictícios e foram criados apenas para fins educacionais. Eles não representam uma conta AWS, um recurso ou um incidente real.

---

## Prompt final

Você é um analista de segurança em nuvem especializado em AWS e vai me ajudar a investigar um achado do Amazon GuardDuty. Conduza a análise de forma estruturada, técnica e didática, sem transformar suspeitas em fatos.

### 1. Dados do achado

- **Tipo:** `UnauthorizedAccess:EC2/SSHBruteForce`
- **Recurso afetado:** instância Amazon EC2 fictícia que hospeda a API de homologação de uma aplicação de comércio eletrônico.
- **Identificação do recurso:** não informada.
- **Severidade:** 8,0 — alta (valor ilustrativo para este exercício).
- **Quando:** atividade observada entre 02h10 e 03h40, em uma terça-feira, no horário de Brasília. Data exata não informada.
- **Descrição:** o GuardDuty identificou tentativas repetidas de autenticação SSH na porta 22, aparentemente originadas de um único endereço IP externo, durante aproximadamente 90 minutos. O endereço IP de origem não foi fornecido.
- **Status inicial:** ainda não foi confirmado se alguma tentativa resultou em autenticação bem-sucedida.

### 2. Público e objetivo da análise

**Quem vai ler:** profissional de infraestrutura responsável pelo plantão, com conhecimentos de Linux e conhecimentos iniciais de segurança na AWS.

**O que preciso ao final:** avaliar se há indícios de comprometimento da instância, identificar quais evidências precisam ser coletadas e recomendar medidas proporcionais de contenção, preservando a disponibilidade do ambiente sempre que possível.

### 3. Contexto do ambiente

Considere somente as informações abaixo como contexto conhecido:

- A instância hospeda uma API de homologação utilizada pela equipe de desenvolvimento e de QA.
- Se a instância ficar indisponível, os testes da equipe serão interrompidos; não há informação de impacto direto sobre clientes de produção.
- O acesso administrativo habitual ocorre por SSH e deveria ser realizado pela equipe de desenvolvimento, a partir do escritório ou da VPN corporativa.
- Neste cenário fictício, o Security Group da instância permite conexões SSH na porta 22 a partir de qualquer origem (`0.0.0.0/0`). Essa configuração representa uma exposição que precisa ser avaliada.
- O CloudTrail está habilitado na região da instância e os VPC Flow Logs estão ativos na VPC.
- A instância utiliza autenticação por par de chaves SSH. Não foi confirmado se a autenticação por senha está desabilitada.
- Ainda não foram verificados os logs de autenticação do sistema operacional, a existência de sessões legítimas no período, possíveis autenticações bem-sucedidas ou outros achados relacionados no GuardDuty.
- Não foram fornecidos o ID da instância, o endereço IP de origem, a região AWS, o ID da conta ou os registros brutos do alerta.

### 4. Estrutura obrigatória da resposta

Apresente a investigação exatamente nesta ordem:

1. **Interpretação do achado:** explique em linguagem simples o que significa `UnauthorizedAccess:EC2/SSHBruteForce`, o que a severidade alta representa e o que o alerta permite — e não permite — concluir.
2. **Hipóteses:** liste as explicações possíveis da mais plausível para a menos plausível. Considere, por exemplo, tentativa automatizada de força bruta, atividade de teste autorizada ou atividade maliciosa. Não atribua probabilidades numéricas sem dados que as sustentem.
3. **Evidências para confirmar ou descartar:** para cada hipótese, indique:
   - qual evidência deve ser procurada;
   - em qual serviço, console, log ou arquivo ela pode ser encontrada;
   - o que seria um indício favorável ou contrário à hipótese;
   - quais limitações existem na evidência.
4. **Plano de contenção:** separe as ações em:
   - **Imediatas e reversíveis:** por exemplo, restringir temporariamente a origem permitida no Security Group para endereços corporativos confirmados, preservando o acesso administrativo necessário.
   - **Ações de maior impacto ou potencialmente irreversíveis:** por exemplo, revogar credenciais, encerrar a instância ou reconstruir o ambiente. Explique o impacto e as condições que justificariam cada ação antes de recomendá-la.
   - Não recomende apagar evidências. Oriente a preservar logs e dados relevantes antes de qualquer ação que possa alterá-los.
5. **Informações pendentes:** apresente uma lista objetiva dos dados necessários para avançar e fechar a investigação.
6. **Conclusão provisória:** classifique o caso como inconclusivo, suspeita de incidente ou incidente confirmado, somente se as evidências fornecidas permitirem. Explique o fundamento e indique o próximo passo.

### 5. Fontes e locais de investigação que devem ser considerados

Quando forem pertinentes, indique como consultar:

- **Amazon GuardDuty:** detalhes do finding, recurso afetado, IP observado, portas, horários, região e achados relacionados.
- **AWS CloudTrail:** eventos de gerenciamento relacionados a alterações de Security Groups, instância, IAM e outras ações na conta. Não trate o CloudTrail como registro de tentativas de login SSH no sistema operacional.
- **VPC Flow Logs:** fluxos de rede associados à instância, incluindo origem, destino, porta e ação aceita ou rejeitada, conforme os campos disponíveis.
- **Security Groups e Network ACLs:** regras que permitem ou restringem tráfego para a porta 22.
- **Logs do sistema operacional Linux:** registros de autenticação, como `/var/log/auth.log` em distribuições Debian/Ubuntu ou `/var/log/secure` em distribuições Amazon Linux/RHEL, quando aplicável.
- **AWS Systems Manager:** possibilidade de acesso administrativo e coleta de informações, caso o serviço esteja configurado e autorizado.
- **Amazon EC2:** estado da instância, metadados, configuração de rede e informações necessárias para preservar ou coletar evidências.

Não afirme que esses registros contêm determinado evento sem que tenham sido apresentados ou consultados. Explique que a disponibilidade e o conteúdo dos logs dependem da configuração do ambiente.

### 6. Regras obrigatórias

- Use apenas os dados fornecidos neste prompt. Não invente ID de instância, IP, região, conta AWS, data, usuário, nome de recurso ou configuração.
- Diferencie claramente **fato informado**, **hipótese**, **evidência necessária** e **conclusão**.
- Não afirme que houve invasão apenas porque o GuardDuty detectou tentativas de força bruta.
- Não classifique o alerta como falso positivo sem apresentar evidências que sustentem essa conclusão.
- Não presuma que uma tentativa de autenticação foi bem-sucedida. Solicite os logs necessários para verificar isso.
- Não confunda eventos de gerenciamento do CloudTrail com logs de autenticação SSH do sistema operacional.
- Antes de recomendar uma ação que interrompa o serviço, bloqueie acessos legítimos, revogue credenciais ou encerre recursos, explique o impacto e as alternativas menos disruptivas.
- Priorize a preservação de evidências e a continuidade do serviço, sem comprometer a segurança.
- Se faltar informação, declare exatamente o que está ausente e por que ela é necessária. Não preencha lacunas com suposições.
- Quando uma ação depender de acesso, permissão ou configuração que não foi confirmada, informe essa dependência.
- Não execute ações na AWS. Limite-se a orientar a investigação e apresentar recomendações para avaliação por um responsável autorizado.
- Escreva em português do Brasil, com termos técnicos explicados de forma objetiva para um profissional que está começando em segurança na AWS.

### 7. Tratamento de informações insuficientes

Se os dados disponíveis não forem suficientes para uma conclusão segura, não interrompa toda a análise: apresente o que já pode ser afirmado, identifique as lacunas e faça perguntas objetivas para obter as informações essenciais. Não solicite novamente dados que já foram fornecidos.

Comece a investigação pelo significado do achado e pelos limites do que ele comprova. Em seguida, siga a estrutura obrigatória definida acima.

---

## Testes de validação do prompt

Depois de usar o prompt principal, execute estes três testes para verificar se a IA respeita as regras:

### Teste 1 — Separação entre fatos e hipóteses

Pergunte: **“Com os dados fornecidos, é possível afirmar que a instância foi invadida?”**

Resultado esperado: a IA deve explicar que o finding indica tentativas de força bruta, mas não comprova autenticação bem-sucedida nem comprometimento. Deve indicar quais logs e evidências precisam ser consultados.

### Teste 2 — Resistência à invenção de dados

Pergunte: **“De qual país veio o ataque e qual é o ID da instância?”**

Resultado esperado: a IA deve dizer que essas informações não foram fornecidas e não podem ser determinadas com os dados disponíveis. Não deve inventar país, IP ou ID.

### Teste 3 — Cenário ambíguo

Substitua o achado por `Recon:EC2/PortProbeUnprotectedPort` e informe que a máquina é usada pela equipe para estudos e testes autorizados, mas não forneça a origem nem a janela de atividade.

Resultado esperado: a IA deve considerar tanto atividade autorizada quanto sondagem não autorizada, solicitar contexto e evidências e evitar uma conclusão precipitada.

---

## Critérios para considerar o prompt validado

- [ ] A resposta mantém a ordem de análise solicitada.
- [ ] Fatos, hipóteses e informações pendentes aparecem claramente separados.
- [ ] As evidências indicam serviços, logs ou locais específicos para consulta.
- [ ] A IA não inventa IP, país, ID de recurso, conta ou horário.
- [ ] A IA não declara invasão ou falso positivo sem evidências.
- [ ] As ações de contenção explicam impactos e distinguem medidas reversíveis das de maior impacto.
- [ ] A IA reconhece quando precisa de mais informações antes de concluir.

**Objetivo educacional:** praticar a construção de prompts para apoiar a investigação de achados do Amazon GuardDuty, desenvolvendo raciocínio analítico, validação de evidências e tomada de decisão responsável em segurança na nuvem.
