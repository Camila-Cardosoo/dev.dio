##  Sobre o Projeto

Este repositório reúne a documentação prática e reflexiva de um desafio sobre simulação educacional de malwares em Python, abordando Ransomware e Keylogger.

O foco principal do projeto não é ofensivo, mas **analítico e defensivo**: compreender como esses comportamentos operam em alto nível, que brechas técnicas e humanas costumam ser exploradas e quais camadas de proteção reduzem ou neutralizam o impacto no mundo real.

### Objetivos Alcançados
* Compreender os conceitos e fluxos de funcionamento de Ransomware e Keylogger em ambiente seguro.
* Analisar como ameaças exploram falhas de configuração, permissões e engenharia social.
* Documentar estratégias de prevenção, detecção, resposta e recuperação.
* Estruturar o repositório no GitHub como parte do portfólio técnico.




 Módulo 1: Ransomware Simulado

### Como Funciona na Prática

Um ransomware restringe o acesso aos dados de uma vítima — geralmente por criptografia — e condiciona a liberação ao pagamento de um resgate. Na simulação educacional:

* Escopo controlado: A atuação é restrita a arquivos fictícios criados especificamente para o laboratório.
* Criptografia e recuperação: O fluxo demonstra como dados legíveis podem se tornar ilegíveis por meio de cifragem e como a chave correspondente permite restaurar o ambiente de teste.
* Mensagem de resgate: Simula o aviso deixado ao usuário informando o bloqueio dos arquivos e o procedimento didático de recuperação.

### O Que o Cenário Evidencia

* A importância de isolar testes e nunca executar scripts de alteração de arquivos em diretórios reais ou de produção.
* Como o bloqueio de dados pode paralisar operações e exigir planos de contingência rápidos.

---

##  Módulo 2: Keylogger Simulado

### Como Funciona na Prática

Um **keylogger** monitora e registra teclas pressionadas com o objetivo de capturar informações sensíveis (como credenciais, mensagens ou dados financeiros). Na simulação educacional:

* **Registro em arquivo `.txt`:** Demonstra a captura de eventos de teclado e a organização do registro em formato texto para análise.
* **Discussão sobre furtividade:** Aborda como processos tentam passar despercebidos do usuário, além das limitações dessa abordagem diante de monitoramento de processos e análises comportamentais.
* **Envio automatizado por e-mail:** Ilustra o conceito de exfiltração de dados por canais de rede, reforçando a necessidade de não expor credenciais reais no código e de controlar o tráfego de saída.

---

## Vulnerabilidades e Brechas Humanas

Ataques reais combinam falhas técnicas com fatores humanos:

# Engenharia social e phishing: Mensagens urgentes, anexos falsos e downloads de fontes duvidosas são portas de entrada frequentes.
# Privilégios excessivos:** Contas com permissões administrativas amplas aumentam o alcance de qualquer processo não autorizado.
# Falta de atualização e segmentação:** Sistemas sem correções de segurança ou redes sem restrição de saída facilitam a execução e a comunicação externa de ameaças.
# Reutilização de senhas e falta de MFA:** Aumentam o impacto caso informações sensíveis sejam expostas.

---

## Estratégias de Defesa e Prevenção

A proteção contra ameaças como ransomware e keyloggers exige defesa em profundidade, combinando controles técnicos, processos e pessoas:

# Antivírus e EDR:** Ajudam a identificar comportamentos suspeitos, alterações anômalas em arquivos e atividades incomuns no sistema.
# Firewall e controle de rede:** Restringem conexões de saída não autorizadas e reduzem a capacidade de infiltração de dados ou comunicação externa indevida.
# Sandboxing:** Permite analisar arquivos ou comportamentos suspeitos em ambiente isolado, protegendo o sistema principal.
# Backups (regra 3-2-1):** Ter múltiplas cópias em mídias distintas, incluindo ao menos uma cópia offline ou isolada, é fundamental para restaurar dados após um incidente de ransomware sem depender de pagamento de resgate.
# Autenticação multifator (MFA) e princípio do menor privilégio:** Limitam o impacto de credenciais comprometidas e restringem permissões ao estritamente necessário.
# Conscientização do usuário:** Treinamento contínuo para reconhecer tentativas de phishing, validar links/remetentes e adotar hábitos seguros reduz drasticamente o sucesso de ataques.

---

Reflexão Final

Simular e documentar esses cenários em ambiente controlado mostra que a segurança da informação depende tanto de controles técnicos e arquitetura quanto de hábitos preventivos e preparo para recuperação. Entender o funcionamento das ameaças torna mais claro onde aplicar barreiras e como responder com rapidez.
