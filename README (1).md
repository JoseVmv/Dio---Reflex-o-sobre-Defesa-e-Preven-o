# 🛡️ Simulando Malwares em Python: Uma Reflexão sobre Defesa e Prevenção

> Desafio de projeto — **Digital Innovation One (DIO)**
> Trilha escolhida: **Reflexão sobre Defesa** (documentação e estudo teórico, sem implementação de código ofensivo)

---

## 📌 Sobre este repositório

Este repositório documenta meus estudos sobre o funcionamento de dois tipos clássicos de malware — **Ransomware** e **Keylogger** — a partir do conteúdo do curso da DIO sobre simulação de ameaças em Python. Em vez de implementar o código ofensivo dos exemplos, optei pela trilha de **Reflexão sobre Defesa**: compreender, em nível conceitual, como esses ataques se comportam, quais vulnerabilidades técnicas e humanas eles exploram, e — principalmente — como um analista de segurança (SOC/Blue Team) pode preveni-los, detectá-los e responder a eles.

Essa escolha está alinhada com a abordagem que venho seguindo nos meus estudos de cibersegurança: priorizar a lógica de **detecção e resposta** em vez da lógica de **construção de ferramentas ofensivas**. Entender como um ataque funciona "por fora" (seus artefatos, indicadores e efeitos observáveis) já é suficiente para construir defesas eficazes, sem a necessidade de reproduzir código malicioso funcional.

---

## 🎯 Objetivos de aprendizagem

- Compreender o funcionamento prático (em nível conceitual) de Ransomware e Keylogger;
- Identificar como esses malwares exploram vulnerabilidades técnicas e falhas humanas;
- Refletir sobre estratégias de defesa, prevenção e detecção;
- Conectar os conceitos do desafio com práticas reais de SOC/Blue Team;
- Documentar o aprendizado como peça de portfólio técnico no GitHub.

---

## 🧪 Metodologia

Assisti às aulas e revisei os materiais de apoio do curso (slides e pacote de códigos de exemplo, que utilizam bibliotecas como `cryptography` (Fernet), `pynput` e `smtplib`). A partir disso, este documento foi estruturado em três blocos:

1. **Como o Ransomware funciona** — visão conceitual do ciclo de vida do ataque;
2. **Como o Keylogger funciona** — visão conceitual da captura e exfiltração de dados;
3. **Reflexão sobre defesa** — medidas de prevenção, detecção e resposta, incluindo uma conexão com o laboratório de SOC (Wazuh + Zeek) que mantenho para estudo prático de Blue Team.

> ⚠️ **Nota sobre escopo**: este repositório não contém código executável de ransomware ou keylogger. O objetivo é documentar o raciocínio por trás dessas ameaças e das defesas contra elas, não fornecer uma ferramenta de ataque.

---

## 🔐 Parte 1 — Como funciona um Ransomware (visão conceitual)

Um ransomware é, em essência, um programa que **nega o acesso legítimo a dados ou sistemas** até que uma exigência (geralmente financeira) seja atendida. O ciclo de ataque costuma seguir fases bem definidas:

| Fase | O que acontece |
|---|---|
| **1. Acesso inicial** | O malware chega à vítima via phishing, anexos maliciosos, exploração de serviços expostos (ex: RDP sem MFA) ou downloads de sites comprometidos. |
| **2. Execução e persistência** | O payload é executado e, em muitos casos, cria mecanismos para sobreviver a reinicializações (chaves de registro, tarefas agendadas). |
| **3. Descoberta e movimentação** | O malware mapeia discos, compartilhamentos de rede e, em ataques mais sofisticados, se espalha lateralmente antes de agir. |
| **4. Impacto (criptografia)** | Os arquivos são criptografados com algoritmos simétricos (como o esquema usado pela biblioteca `Fernet`, baseado em AES), e a chave de descriptografia é mantida apenas com o atacante. |
| **5. Extorsão** | É exibida uma "nota de resgate" com instruções de pagamento (geralmente em criptomoeda) e um prazo. Variantes modernas praticam *dupla extorsão*: além de criptografar, exfiltram os dados e ameaçam vazá-los. |
| **6. Limpeza de rastros** | Muitas variantes apagam cópias de sombra (*shadow copies*) e backups locais para dificultar a recuperação sem pagamento. |

### Indicadores de comprometimento (IOCs) típicos
- Pico anômalo de operações de leitura/escrita em disco em curto intervalo de tempo;
- Mudança em massa de extensões de arquivos;
- Criação de arquivos de "nota de resgate" (`README.txt`, `DECRYPT_INSTRUCTIONS.html`, etc.) em múltiplos diretórios;
- Execução de comandos de exclusão de shadow copies (`vssadmin delete shadows`);
- Tráfego de rede incomum para endereços associados a infraestrutura de comando e controle (C2).

---

## ⌨️ Parte 2 — Como funciona um Keylogger (visão conceitual)

Um keylogger é um software (ou, em casos mais raros, hardware) que **intercepta e registra as teclas digitadas** pelo usuário, com o objetivo de capturar informações sensíveis como senhas, dados bancários e conversas privadas.

### Como a captura acontece
- O programa se conecta às APIs de baixo nível do sistema operacional responsáveis por eventos de teclado (no Windows, por exemplo, via *hooks* como `SetWindowsHookEx`; em Python, bibliotecas como `pynput` abstraem esse processo para fins educacionais e de automação legítima);
- Cada tecla capturada é registrada, geralmente em um arquivo de log local em formato `.txt`.

### Técnicas de furtividade
Para passar despercebido, um keylogger malicioso costuma:
- Ocultar o processo em segundo plano, sem janela visível;
- Usar nomes de arquivo e processo que imitam componentes legítimos do sistema;
- Configurar persistência para ser reiniciado junto com o sistema operacional.

### Exfiltração dos dados
O arquivo de log é inútil para o atacante se permanecer apenas na máquina da vítima. Por isso, variantes reais frequentemente automatizam o envio periódico dos dados capturados — por exemplo, via protocolo SMTP (`smtplib`), upload para um servidor remoto, ou canais de comando e controle (C2).

### Indicadores de comprometimento (IOCs) típicos
- Processos desconhecidos registrando *hooks* de teclado;
- Conexões SMTP ou HTTP(S) de saída não habituais, partindo de processos que normalmente não fazem rede;
- Arquivos de log crescendo continuamente em diretórios incomuns (ex: pastas temporárias ou ocultas);
- Softwares de segurança reportando tentativas de acesso a APIs de captura de entrada.

---

## 🛡️ Parte 3 — Reflexão sobre Defesa e Prevenção

Entender a lógica do ataque é só metade do trabalho de um analista Blue Team — a outra metade é traduzir esse entendimento em **controles de prevenção, detecção e resposta**. Organizei essa reflexão em quatro camadas.

### 1. Prevenção técnica

- **Antivírus / EDR (Endpoint Detection and Response)**: soluções modernas vão além de assinaturas estáticas, usando análise comportamental para identificar padrões típicos de ransomware (criptografia em massa) e keyloggers (hooking de teclado);
- **Firewall (perimetral e de host)**: bloqueia conexões de saída não autorizadas, dificultando a comunicação com servidores de C2 e a exfiltração de dados capturados;
- **Sandboxing**: anexos de e-mail e arquivos suspeitos podem ser detonados em um ambiente isolado antes de chegarem ao endpoint do usuário, revelando comportamento malicioso sem risco real;
- **Gestão de patches e vulnerabilidades**: grande parte dos ataques de ransomware explora falhas conhecidas (e já corrigidas) em serviços expostos — manter sistemas atualizados reduz drasticamente a superfície de ataque;
- **Backups seguindo a regra 3-2-1** (3 cópias, 2 mídias diferentes, 1 fora do local) e, idealmente, *imutáveis* ou *offline*, para que não sejam criptografados junto com os dados originais;
- **Segmentação de rede**: limita o movimento lateral, contendo um possível comprometimento a um segmento menor;
- **Autenticação multifator (MFA) e princípio do menor privilégio**: reduz o impacto de credenciais roubadas por um keylogger, já que uma senha capturada sozinha não é suficiente para autenticação;
- **Segurança de e-mail**: filtros anti-phishing, SPF/DKIM/DMARC e bloqueio de macros/executáveis em anexos reduzem o vetor de entrada mais comum para ambas as ameaças.

### 2. Detecção e monitoramento (ótica SOC/Blue Team)

Esse é o ponto em que mais me conecto com a prática: venho estruturando um laboratório pessoal de SOC (Wazuh como SIEM/HIDS e uma VM Ubuntu dedicada a monitoramento de rede) justamente para treinar esse tipo de detecção na prática. Alguns dos princípios aplicáveis aos dois cenários do desafio:

- **SIEM** centraliza e correlaciona logs de múltiplas fontes (endpoints, firewall, e-mail), permitindo identificar, por exemplo, um processo que passou a gerar volume incomum de escrita em disco (possível ransomware) ou uma conexão SMTP de saída originada por um processo que nunca fez isso antes (possível exfiltração de keylogger);
- **Regras comportamentais** (em vez de apenas assinaturas) são essenciais, já que variantes de malware mudam constantemente seu código, mas raramente mudam seu comportamento de fundo;
- **Threat hunting** proativo — procurar ativamente por IOCs como os listados nas seções anteriores, em vez de esperar por um alerta automático;
- **Monitoramento de integridade de arquivos (FIM)** ajuda a detectar criptografia em massa ou criação de notas de resgate quase em tempo real.

### 3. Conscientização do usuário

A maioria dos incidentes de ransomware e keylogger começa com uma **falha humana**, não uma falha técnica — um clique em anexo malicioso, uma senha reutilizada, um link de phishing convincente. Por isso:

- Treinamentos periódicos e simulações de phishing ajudam a criar o hábito de desconfiar de solicitações urgentes ou incomuns;
- Políticas claras de uso de dispositivos, senhas e compartilhamento de arquivos reduzem a exposição;
- Canais simples para o usuário reportar algo suspeito (sem medo de punição) aceleram a detecção precoce.

### 4. Resposta a incidentes

Mesmo com boas defesas, nenhum controle é 100% eficaz — por isso um plano de resposta é indispensável:

- Isolamento imediato do host afetado para conter a propagação;
- Preservação de evidências (logs, memória, imagens de disco) para análise forense;
- Restauração a partir de backups íntegros, em vez de considerar o pagamento do resgate (que não garante a devolução dos dados e financia novos ataques);
- Comunicação estruturada com stakeholders e, quando aplicável, autoridades;
- Lições aprendidas documentadas para fechar a brecha que permitiu o incidente.

---

## 💡 Aprendizados e conclusão

Este desafio reforçou, na prática, algo que considero central para quem estuda para atuar em um SOC: **para defender bem, é preciso entender o ataque — mas entender não é o mesmo que construir**. Compreender as fases de um ransomware e a lógica de captura de um keylogger me ajuda a reconhecer os indicadores certos, priorizar os controles certos e pensar como um analista de detecção, sem a necessidade de operar ferramentas ofensivas reais.

A conexão mais valiosa que fiz foi perceber o quanto esse raciocínio se aplica diretamente ao laboratório de monitoramento que venho construindo: cada IOC discutido aqui (picos de I/O, conexões SMTP anômalas, criação de arquivos suspeitos) é exatamente o tipo de evento que um SIEM bem configurado deveria conseguir correlacionar e alertar.

---

## 📚 Referências e materiais de apoio

- [Python — Documentação Oficial](https://docs.python.org/3/)
- [cryptography (Fernet) — Documentação](https://cryptography.io/)
- [pynput — Biblioteca de captura de teclado](https://pypi.org/project/pynput/)
- [smtplib — Envio de e-mails com Python](https://docs.python.org/3/library/smtplib.html)
- [GitHub Markdown — Guia de formatação](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- Materiais e slides do desafio fornecidos pela DIO

---

## ⚠️ Aviso ético

Este material tem fins exclusivamente educacionais, dentro do contexto do curso da DIO. Nenhum código de ataque funcional foi desenvolvido ou executado fora de um ambiente controlado. O objetivo deste repositório é documentar raciocínio defensivo (Blue Team), não fornecer instruções para construção de malware.

---

**Autor:** José Vitor
**Curso:** Simulação de Malwares com Python — Digital Innovation One (DIO)
**Trilha:** Reflexão sobre Defesa
