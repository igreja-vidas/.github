# Governança dos apps

**Versão 1.0 · 15 de dezembro de 2026**

Este documento diz quem decide, quais regras valem e como as pessoas são protegidas nos apps desenvolvidos pelo Bispo Enéas Araújo, publicados nas contas [eneas-ena](https://github.com/eneas-ena) e [igreja-vidas](https://github.com/igreja-vidas).

Cada tema separa duas coisas:

- **Já vale:** praticado hoje, conforme os limites indicados em cada item.
- **Meta:** ainda não é cumprido em todos os apps. Os prazos estão na [seção 10](#10-metas-e-prazos).

## 1. Alcance

O documento vale para todos os repositórios das duas contas. Se um repositório tiver um `GOVERNANCE.md` próprio, vale o dele naquilo que for mais protetor.

Os apps se dividem em três níveis, conforme os dados que guardam. Quanto maior o nível, maior o cuidado.

| Nível | O que guarda | Exemplos |
|---|---|---|
| **1. Sem dados de outras pessoas** | Nada, ou só dados do próprio autor ou do aparelho de quem usa | Jogos bíblicos, Cronologia Bíblica, UNI, Despesas |
| **2. Dados pessoais comuns** | Nome, e-mail, telefone, agenda, pagamento, gravações | Studio Grace, Pregador Visual, Escola de Líderes, Ar em Dia, SCRIBA |
| **3. Dados sensíveis, de menores ou cadastro completo** | Fé, saúde, CPF, dados de adolescentes | RECEBER, Mentor, Meu Treino Visual, Sofia |

Na dúvida entre dois níveis, vale o maior.

## 2. Quem decide

| Papel | Quem | O que faz |
|---|---|---|
| **Responsável** | Bispo Enéas Araújo | Decide o que é criado, publicado e retirado do ar. Responde por este documento. |
| **Substituto** | Márcio Tullio (Vice-Presidente) | Atende pedidos e incidentes quando o responsável estiver impedido. |
| **Dono do uso** | Quem usa o app com o seu próprio público (a igreja, um profissional) | Decide quais dados coleta do seu público e cuida do acesso da sua equipe. |
| **Assistentes de IA** | Claude e outras ferramentas | Ajudam a escrever e testar. Não decidem nem respondem pelo resultado. |

**Regras de decisão**

1. Nenhum app de nível 3 recebe dados reais antes de passar pela [lista da seção 9](#9-lista-antes-de-publicar).
2. Apagar dados, banco ou repositório exige cópia de segurança e confirmação do responsável.
3. Quando a pressa e a proteção das pessoas entram em conflito, a publicação espera.

## 3. Princípios éticos

1. **A pessoa vem antes do dado.** Um visitante é alguém a ser cuidado, e a sua ficha serve só para isso.
2. **O sigilo pastoral fica fora dos apps.** Conteúdo de aconselhamento não é registrado em app nem enviado a uma IA. Os apps podem guardar apenas o horário do encontro.
3. **A fé não é usada como pressão.** Nenhum app condiciona acolhimento, oração ou participação ao preenchimento de dados.
4. **Dados não são vendidos,** cedidos para propaganda nem usados em campanha política.
5. **Honestidade sobre a doutrina.** Os apps de teologia seguem uma linha definida (evangélica, conservadora e batista tradicional) e devem dizer isso a quem os usa.
6. **Respeito ao trabalho alheio.** Textos bíblicos, imagens, músicas e códigos de terceiros só são publicados com licença, autorização ou em domínio público. Traduções protegidas da Bíblia não são colocadas em repositório público.

## 4. Privacidade

Base: Lei Geral de Proteção de Dados (LGPD, Lei nº 13.709/2018). Ela trata convicção religiosa, filiação a organização religiosa e saúde como **dados sensíveis** (art. 5º, II), que em regra pedem consentimento específico e destacado (art. 11).

### O que é coletado

| App | Dados | Para quê | Quem vê |
|---|---|---|---|
| **RECEBER** | Nome, WhatsApp, endereço (na decisão), culto, pedido de oração, motivo da decisão, rede e líder | Acolher visitantes e acompanhar decisões | Equipe com a senha de acesso total |
| **Mentor** | Cadastro do aluno, incluindo CPF, nascimento e endereço; notas e mensalidades | Vida acadêmica no curso teológico | O aluno e a administração do curso |
| **Meu Treino Visual** | Nome, contato, nascimento, peso, altura, condições de saúde, fotos e histórico de treino | Montar treinos adequados a cada aluno | O aluno e o seu professor |
| **Studio Grace** | Nome, WhatsApp, horários e pagamentos | Agendar e confirmar serviços | A cliente e as profissionais |
| **Sofia** | Nome, conta de acesso e respostas de estudo | Plano de estudos para o ENEM | O aluno e o responsável pelo app |

### Regras

1. **Coletar o mínimo.** Cada campo precisa de um motivo. Sem motivo, o campo sai.
2. **Usar só para o fim informado.** Um novo uso pede um novo aviso e, quando for o caso, novo consentimento.
3. **Guardar só pelo tempo necessário:**

| Dado | Prazo |
|---|---|
| Ficha de visitante que não voltou nem está em acompanhamento | 1 ano, depois é apagada |
| Pessoa em acompanhamento | Enquanto durar o acompanhamento |
| Registro de incidente com dados pessoais | 5 anos, no mínimo |
| Demais dados | Enquanto durar o uso do serviço ou houver obrigação legal |

4. **Menores de 18 anos.** A Sofia só aceita aluno menor de idade depois da autorização do pai, da mãe ou do responsável legal. Sem ela, o cadastro não é aprovado. A mesma regra vale para qualquer app futuro que guarde dados de crianças ou adolescentes.
5. **Serviços de fora.** Os apps usam Supabase (banco de dados), GitHub e Vercel (publicação), Cloudflare (intermediação) e Anthropic (IA), além da Stability AI na edição de imagens do Imago e da AssemblyAI na transcrição de áudio. Alguns processam dados fora do Brasil, e o aviso de privacidade precisa dizer isso.

### Direitos de quem tem dados guardados

Qualquer pessoa pode, **sem custo**, perguntar se há dados seus, receber uma cópia, corrigir, pedir que sejam apagados, retirar o consentimento e saber com quem foram compartilhados.

- **Contato:** [eneaspr+vidas@gmail.com](mailto:eneaspr+vidas@gmail.com)
- **Prazo de resposta:** até 15 dias.
- Antes de entregar ou apagar dados, confirmamos a identidade de quem pede, sem exigir documentos além do necessário.
- Não publique dados pessoais em *issues* do GitHub: elas são públicas.
- Quem não ficar satisfeito pode recorrer à Autoridade Nacional de Proteção de Dados ([ANPD](https://www.gov.br/anpd)).

**Já vale:** no RECEBER, a equipe com acesso total pode corrigir e excluir fichas pelo próprio app; a Sofia só libera cadastros aprovados pelo responsável.
**Meta:** aviso de privacidade e consentimento nas telas de cadastro; rotina para apagar as fichas vencidas.

## 5. Segurança

1. **Nenhuma chave secreta no código.** Chaves de IA e de administração ficam guardadas no Cloudflare ou no Supabase. Só a chave pública do Supabase pode aparecer em um arquivo publicado.
2. **A proteção fica no banco.** Esconder um botão na tela não protege nada. Toda tabela tem regra de acesso (RLS) e permissões definidas no mesmo script que a cria.
3. **Login real.** Senha ou PIN escrito no código não conta como proteção. Os apps pessoais usam o login padrão (`porteiro.js`).
4. **Toda chamada à IA é identificada.** O Worker só responde a quem está autorizado, e cada atualização do app precisa manter essa identificação.
5. **Menor acesso possível.** Cada pessoa vê apenas o que a sua função exige. Quem sai da equipe perde o acesso no mesmo dia; se a senha era compartilhada, ela é trocada.
6. **Cópias de segurança.** Todo banco de nível 2 ou 3 tem cópia fora do Supabase, protegida por senha, e a restauração é testada.
7. **Contas principais protegidas.** GitHub, Supabase, Cloudflare, Vercel, Anthropic e o e-mail ligado a elas usam verificação em duas etapas.

**Já vale:** o levantamento de 15/12/2026 não encontrou chave secreta dos apps na versão atual dos repositórios públicos.
**Meta:** conferir os itens 4, 6 e 7 em todas as contas e em todos os apps.

### Se algo der errado

Incidente é qualquer acesso, perda, alteração ou exposição indevida de dados.

1. **Conter:** tirar o app do ar, ou trocar as chaves e senhas afetadas.
2. **Registrar:** data, o que aconteceu, quais dados, quantas pessoas e o que foi feito.
3. **Avaliar:** há risco ou dano relevante? Dados sensíveis, financeiros, de senha ou de menores pedem atenção maior.
4. **Comunicar:** se houver risco ou dano relevante, avisar a ANPD e as pessoas afetadas em até **3 dias úteis**.
5. **Corrigir e aprender:** resolver a causa e, se preciso, mudar este documento.

Para relatar uma falha de segurança, use o contato da seção 4. Não abra uma *issue* pública.

## 6. Uso de inteligência artificial

1. **Avisar.** Quem conversa com uma IA ou lê um conteúdo gerado por ela precisa saber disso.
2. **Revisar.** Sermões, estudos, aulas e devocionais produzidos com IA só são usados ou publicados depois de revisão humana, incluindo a conferência das referências bíblicas e das citações.
3. **Não enviar o que identifica.** Nome, telefone, endereço, CPF, pedido de oração e motivo de decisão não são enviados a uma IA.
4. **Saúde com cautela.** O Meu Treino Visual pode enviar à IA idade, peso, altura, condições de saúde e observações, sem o campo de nome, para sugerir um treino. Isso exige consentimento do aluno. A sugestão é revisada pelo professor e não substitui orientação médica.
5. **A IA não decide sobre pessoas.** Aprovação, nota final, acompanhamento pastoral e acesso são decisões humanas.
6. **Código feito com IA é testado** antes de ser publicado, e o responsável responde por ele.

**Já vale:** o RECEBER não usa IA.
**Meta:** aviso visível em todos os apps que usam IA e consentimento específico no Meu Treino Visual.

## 7. Acessibilidade

Referência: [WCAG 2.2](https://www.w3.org/TR/WCAG22/), nível AA. A igreja recebe idosos, pessoas com baixa visão e pessoas com pouca prática em tecnologia, e os apps precisam servir a todos.

1. Texto com contraste suficiente nos modos claro e escuro.
2. Tudo funciona pelo teclado e faz sentido para um leitor de tela.
3. Imagem informativa tem descrição; campo de formulário tem nome.
4. A cor nunca é o único sinal de uma informação.
5. Botões grandes o bastante para o dedo e linguagem simples.
6. O zoom acidental por **duplo toque** pode ser bloqueado. O zoom com **dois dedos** deve continuar funcionando, porque há quem dependa dele para ler. A exceção são os apps em que os dois dedos têm outra função (desenho, edição, jogos e telas de palco); nesses, o texto precisa poder ser aumentado de outro modo.
7. Quem pede menos animação no aparelho recebe menos animação.

**Já vale,** entre os 67 apps verificados em 15/12/2026: 51 têm recursos de tema claro e escuro e 32 respeitam o pedido de menos animação.
**Meta:** rever os 27 apps cuja configuração restringe o zoom com dois dedos, liberá-lo onde não houver a exceção do item 6 e testar os apps de nível 3 com leitor de tela.

## 8. Rastreabilidade

É a capacidade de responder: *o que mudou, quando, por quê e como voltar atrás?*

1. **O GitHub é a fonte oficial.** Toda alteração parte da versão publicada, nunca de uma cópia antiga guardada no computador.
2. **Número de versão na tela,** no formato `maior.menor.correção` (por exemplo, 2.1.0), alterado a cada publicação.
3. **Mensagem que explica.** No lugar de "Add files via upload", escrever a versão e o motivo: `v2.1.1: corrige o registro de carga`.
4. **README em cada repositório:** o que o app faz, onde ficam os dados, quais serviços usa e como publicar.
5. **Banco também tem histórico.** Os scripts SQL ficam guardados e datados. Dados reais nunca vão para o repositório.
6. **Decisões importantes ficam anotadas,** com data e motivo, no README ou no histórico deste documento.

**Já vale,** entre os 67 apps verificados: 57 têm número de versão, 48 avisam quando há versão nova e 48 têm README.
**Meta:** completar os que faltam e adotar a mensagem de publicação com versão e motivo.

## 9. Lista antes de publicar

**Todos os apps**

- [ ] Parti da versão que está no GitHub hoje.
- [ ] Mudei o número da versão.
- [ ] Não há chave secreta, senha nem dado real nos arquivos.
- [ ] Testei no celular ou iPad, nos modos claro e escuro.
- [ ] O login e as chamadas à IA continuam protegidos.
- [ ] Escrevi a versão e o motivo na mensagem de publicação.

**Níveis 2 e 3, além dos itens acima**

- [ ] Cada campo pedido tem um motivo.
- [ ] O aviso de privacidade aparece antes do envio.
- [ ] Sem login, não consigo ler dados de ninguém.
- [ ] Existe cópia de segurança recente.

**Nível 3, além dos itens acima**

- [ ] O consentimento é específico, destacado e fica registrado.
- [ ] Para menor de 18 anos, há autorização do responsável legal.
- [ ] Sei como localizar, corrigir e apagar os dados de uma pessoa.
- [ ] Nenhum dado que identifique alguém é enviado à IA.

## 10. Metas e prazos

| Prazo | Meta |
|---|---|
| **31/01/2027** | Verificação em duas etapas em todas as contas principais |
| **31/01/2027** | Conferir a proteção das chamadas à IA em todos os apps |
| **31/03/2027** | Aviso de privacidade e consentimento no RECEBER, Mentor, Meu Treino Visual, Studio Grace e Sofia |
| **31/03/2027** | Rotina para apagar fichas de visitantes com mais de 1 ano |
| **31/03/2027** | Cópia de segurança e teste de restauração dos bancos de níveis 2 e 3 |
| **30/06/2027** | Zoom com dois dedos revisto nos 27 apps e teste com leitor de tela nos apps de nível 3 |
| **30/06/2027** | README e número de versão em todos os apps |

## 11. Revisão deste documento

O documento é revisto a cada seis meses e também quando surgir um app de nível 3, ocorrer um incidente ou mudar a lei. A próxima revisão é em **junho de 2027**.

| Versão | Data | Mudança |
|---|---|---|
| 1.0 | 15/12/2026 | Primeira versão |

### Referências

- [LGPD, Lei nº 13.709/2018](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm)
- [Resolução CD/ANPD nº 2/2022, agentes de pequeno porte](https://www.normasbrasil.com.br/norma/resolucao-2-2022_426801.html)
- [Resolução CD/ANPD nº 15/2024, comunicação de incidentes](https://www.legisweb.com.br/legislacao/?id=458235)
- [WCAG 2.2, acessibilidade na web](https://www.w3.org/TR/WCAG22/)

*Este documento orienta a prática dos apps e não substitui a avaliação de um advogado.*
