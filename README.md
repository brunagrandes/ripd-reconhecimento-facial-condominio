# RIPD: Reconhecimento Facial em um Condomínio

**Estudo de caso fictício · Governança, Risco e Conformidade · Privacidade e LGPD**

Relatório de Impacto à Proteção de Dados Pessoais (RIPD) para a troca das tags de acesso por biometria facial num condomínio residencial.

> O Residencial Ipê é um condomínio fictício. Os riscos, notas, prazos e medidas foram definidos para fins de estudo. Este material não é parecer jurídico.

📽️ **Apresentação completa:** [RIPD Reconhecimento Facial em um Condomínio.pdf](RIPD%20Reconhecimento%20Facial%20em%20um%20Condom%C3%ADnio.pdf)

---

## Sumário

1. [O cenário](#1-o-cenário)
2. [Por que um RIPD?](#2-por-que-um-ripd)
3. [Enquadramento](#3-enquadramento)
4. [Agentes de tratamento](#4-agentes-de-tratamento)
5. [Ciclo de vida do dado](#5-ciclo-de-vida-do-dado)
6. [Dados e bases legais](#6-dados-e-bases-legais)
7. [Necessidade e proporcionalidade](#7-necessidade-e-proporcionalidade)
8. [Riscos aos titulares](#8-riscos-aos-titulares)
9. [Medidas e risco residual](#9-medidas-e-risco-residual)
10. [A privacidade começa na planta](#10-a-privacidade-começa-na-planta)
11. [Parecer](#11-parecer)
12. [Referências](#12-referências)

---

## 1. O cenário

**Residencial Ipê: o rosto no lugar da tag**

| | |
|---|---|
| **O condomínio** | Prédio residencial fictício com 120 apartamentos, cerca de 400 moradores e 8 funcionários. Hoje o acesso é por tag e interfone. |
| **O projeto** | O síndico propõe reconhecimento facial na portaria e na garagem, com portaria remota terceirizada e cadastro feito pela administradora. |
| **As pessoas afetadas** | Moradores de todas as idades, inclusive crianças e idosos, funcionários, visitantes e prestadores de serviço. |

O RIPD foi feito antes da compra do sistema, para que as decisões de projeto levem os riscos em conta desde o início.

## 2. Por que um RIPD?

**Uma senha vazada se troca. Um rosto, não.**

Para a LGPD, dado biométrico é dado pessoal sensível (art. 5º, II). Se a base do sistema vazar, o morador não tem como trocar o próprio rosto. Por isso a decisão precisa ser avaliada antes, e não depois do incidente.

## 3. Enquadramento

**Um tratamento provavelmente de alto risco**

| Critério | Situação no Residencial Ipê | Resultado |
|---|---|---|
| LGPD art. 38: a ANPD pode exigir RIPD, inclusive de dados sensíveis | O sistema trata biometria facial, que é dado sensível | 🟤 Atende |
| Res. CD/ANPD 2/2022, art. 4º, critério geral | Pode afetar significativamente direitos: o rosto não se troca e os registros revelam a rotina de cada morador | 🟡 Provável |
| Res. CD/ANPD 2/2022, art. 4º, critério específico | Dados sensíveis, além de dados de crianças e idosos | 🟤 Atende |
| Res. CD/ANPD 2/2022, art. 3º, I | Com alto risco, o condomínio perde o tratamento diferenciado de agente de pequeno porte | 🔵 Consequência |

O RIPD não é obrigatório sem pedido da ANPD, mas é a melhor forma de demonstrar responsabilidade e prestação de contas (LGPD art. 6º, X) antes de implantar.

## 4. Agentes de tratamento

**Quem decide, quem executa, quem é afetado**

| Papel | Quem | O que faz |
|---|---|---|
| **Controlador** | O condomínio, representado pelo síndico | Decide a finalidade e os meios do tratamento e responde perante os titulares e a ANPD |
| **Operadores** | Empresa do sistema facial, portaria remota e administradora | Tratam dados em nome do condomínio e seguem as instruções dele (art. 39) |
| **Titulares** | Moradores, funcionários, visitantes e prestadores | Exercem os direitos do art. 18 pelo canal de atendimento do condomínio |

O operador responde junto com o condomínio se descumprir a lei ou as instruções recebidas (LGPD art. 42, §1º, I). Por isso o contrato importa.

## 5. Ciclo de vida do dado

**O caminho de um rosto dentro do sistema**

| Etapa | O que acontece |
|---|---|
| **Coleta** | Foto tirada na administração, com aviso de privacidade e termo de consentimento |
| **Guarda** | O sistema guarda só o template, um modelo matemático do rosto, criptografado |
| **Uso** | Na entrada, a câmera compara o rosto com os templates e libera a porta |
| **Acesso** | A portaria remota vê as câmeras ao vivo. O fornecedor faz o suporte técnico |
| **Descarte** | Template apagado em até 30 dias depois que o morador se muda |

Guardar o template, e não a foto, e definir o prazo de descarte são requisitos propostos neste estudo para a contratação do sistema.

## 6. Dados e bases legais

**O que será tratado, e com qual fundamento**

| Dado | Titulares | Tipo | Base legal |
|---|---|---|---|
| Template biométrico facial | Moradores e funcionários que aderirem | 🟤 Sensível | Consentimento (art. 11, I) |
| Nome, unidade e telefone | Moradores | 🔵 Pessoal | Legítimo interesse (art. 7º, IX) |
| Registros de entrada e saída | Moradores e funcionários | 🔵 Pessoal | Legítimo interesse (art. 7º, IX) |
| Imagens das câmeras | Todos que circulam | 🔵 Pessoal | Legítimo interesse (art. 7º, IX) |
| Nome e documento | Visitantes e prestadores | 🔵 Pessoal | Legítimo interesse (art. 7º, IX) |

**Escolha da base:** a prevenção à fraude (art. 11, II, g) foi descartada como base principal, porque existe alternativa menos invasiva. Com o cadastro opcional, o consentimento é a base coerente.

**Crianças:** sem cadastro facial, por decisão do projeto (art. 14).

## 7. Necessidade e proporcionalidade

**O rosto é mesmo necessário para abrir a porta?**

| Teste | Pergunta | Análise |
|---|---|---|
| **Finalidade** (art. 6º, I) | Para que serve? | Controlar o acesso e proteger moradores e patrimônio. Os dados não podem ser usados para outro fim, como fiscalizar a vida dos moradores. |
| **Necessidade** (art. 6º, III) | Existe meio menos invasivo? | Sim. A tag já cumpre a finalidade. O ganho do rosto é conforto e menos tags clonadas, não uma necessidade absoluta. |
| **Proporcionalidade** | O ganho compensa? | Só se a biometria for opcional e o morador puder entrar com a tag pela mesma porta, sem constrangimento. |

**Resultado do teste:** a biometria pode ser uma opção, nunca a única forma de entrar.

## 8. Riscos aos titulares

**Sete riscos para as pessoas, antes das medidas**

| ID | Risco | P | I | P × I | Nível |
|---|---|:-:|:-:|:-:|---|
| R1 | Imagens das câmeras compartilhadas em grupos de mensagens | 4 | 4 | 16 | 🔴 Alto |
| R2 | Vazamento da base biométrica no fornecedor | 3 | 5 | 15 | 🔴 Alto |
| R3 | Registros de acesso usados para vigiar a rotina dos moradores | 3 | 4 | 12 | 🔴 Alto |
| R4 | Morador obrigado a cadastrar o rosto, sem alternativa | 4 | 3 | 12 | 🔴 Alto |
| R5 | Câmeras captando janelas e portas de apartamentos | 3 | 3 | 9 | 🟡 Médio |
| R6 | Template de ex-moradores guardado sem prazo | 4 | 2 | 8 | 🟡 Médio |
| R7 | Falha de leitura bloqueia a entrada de um morador | 3 | 2 | 6 | 🟡 Médio |

Escala de 1 a 5. Nível = P × I: 1 a 5 baixo, 6 a 11 médio, 12 a 19 alto, 20 a 25 crítico. Mesma metodologia do [Programa de GRC do Estúdio Prumo](https://github.com/SEU-USUARIO/programa-grc-escritorio-arquitetura).

## 9. Medidas e risco residual

**Uma medida para cada risco**

| ID | Medida | Referência | Residual |
|---|---|---|---|
| R1 | Acesso às imagens só pelo síndico, com registro de exportação | LGPD arts. 6º, III e 46 | 🟡 8 · Médio |
| R2 | Template criptografado e contrato com cláusulas de segurança | ISO 27001 A.5.20, A.8.24 | 🟡 10 · Médio |
| R3 | Registros consultados só para apurar ocorrências | LGPD art. 6º, I | 🟡 8 · Médio |
| R4 | Cadastro opcional, com tag na mesma porta | LGPD art. 6º, III | 🟢 3 · Baixo |
| R5 | Projeto de câmeras com máscaras de privacidade | LGPD art. 6º, III | 🟢 3 · Baixo |
| R6 | Exclusão do template em até 30 dias após a mudança | LGPD arts. 15 e 16 | 🟢 2 · Baixo |
| R7 | Liberação manual pela portaria e tag como reserva | ISO 27001 A.8.14 | 🟢 2 · Baixo |

Depois das medidas, nenhum risco fica alto ou crítico. Os riscos médios restantes são aceitos pelo condomínio e revisados uma vez por ano.

## 10. A privacidade começa na planta

**Privacidade desde a concepção**

1. **Câmeras com ângulo pensado.** Nenhuma câmera aponta para janelas ou portas de apartamentos. Onde não dá para evitar, entra máscara de privacidade.
2. **Alternativa na mesma porta.** Leitor de tag ao lado do leitor facial. Quem não aderir entra pelo mesmo caminho, sem fila separada.
3. **Aviso antes da área filmada.** Placa visível na calçada e na garagem, com o canal de contato do condomínio (LGPD art. 9º).
4. **Equipamentos em sala trancada.** Gravador e rede em ambiente com acesso controlado, fora da circulação de moradores e visitantes.

Como arquiteta, olho para o espaço físico junto com o fluxo de dados: muitas medidas de privacidade custam pouco quando entram no projeto, e muito quando entram depois da obra.

## 11. Parecer

**Implantar, com cinco condições**

| Condição | Responsável | Quando |
|---|---|---|
| Cadastro facial opcional, com tag na mesma porta | Síndico | Antes da implantação |
| Contrato com o fornecedor: template criptografado, auditoria e aviso de incidentes | Síndico e jurídico | Na contratação |
| Aviso de privacidade, termo de consentimento e canal do titular | Administradora | Antes do primeiro cadastro |
| Política de imagens e de retenção: câmeras 30 dias, registros 90 dias | Síndico | Antes da implantação |
| Revisão deste RIPD | Conselho do condomínio | Todo ano ou a cada mudança no sistema |

Prazos de retenção propostos para este estudo. Num condomínio real, seriam definidos com o jurídico e aprovados em assembleia.

## 12. Referências

- Lei nº 13.709/2018 (LGPD): arts. 5º, 6º, 7º, 9º, 11, 14, 15, 16, 18, 38, 39, 42 e 46
- Resolução CD/ANPD nº 2/2022: agentes de tratamento de pequeno porte e tratamento de alto risco
- ANPD: perguntas e respostas sobre o Relatório de Impacto à Proteção de Dados Pessoais (2023)
- ISO/IEC 27001:2022: controles do Anexo A
- ISO/IEC 29134: diretrizes para avaliação de impacto à privacidade
- Idec: parecer sobre reconhecimento facial em condomínios

---

**Autora:** Bruna Grandes Rodrigues · Arquiteta e urbanista · Estudante de Governança, Risco e Conformidade
📧 brunagrandesr@gmail.com · Novembro de 2026
