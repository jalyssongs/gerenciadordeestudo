# Gerenciador de Estudo

## Versão 1.11.2

A opção **Agenda por datas** distribui sessões a partir da data de início, respeitando dias e horários, quantidade de matérias por dia e relevância. Sem data final, a agenda segue até distribuir os tópicos pendentes. A data final é opcional; quando há data de prova, a véspera é sugerida, mas pode ser alterada ou removida. Se o prazo não comportar todo o conteúdo, o sistema informa quantos tópicos ficaram sem sessão, sem bloquear o planejamento. A agenda mantém datas fixas e as sugestões de tópicos mudam conforme o conteúdo é concluído.

As metas diárias consideram somente as sessões previstas para aquela data. A legenda do gráfico de tempo foi removida e a distribuição do ciclo aproveita melhor o espaço disponível. Os estilos comuns também padronizam cartões, bordas, foco de teclado e cores do sistema visual.

## Versão 1.11.1

Em **Provas → Editar concurso → Estrutura de avaliação**, escolha o tipo de prova e use **Adicionar prova**. Use **+ Módulo** ou **+ Matéria** na linha que deve receber o item. Questões e pesos alimentam automaticamente os pontos e a participação na prova. Quando o edital informa apenas o total do módulo, deixe a quantidade das matérias em branco. A distribuição estimada aparece identificada. A nota geral do concurso pode ser registrada separadamente e é conferida quando o edital define soma simples.

As matérias adicionadas na estrutura aparecem no **Conteúdo programático**. Abra uma matéria para colar ou importar assuntos, editar tópicos e organizar subtópicos. Regras especiais ficam em **Opções** ou **Regras**. Os ajustes de dedicação ficam em **Análise e planejamento**.

A conversão proporcional usada no exemplo do TJ-SP fica limitada à estrutura de referência desse edital. A fórmula `Nota = Acertos ÷ 70 × 10` não é aplicada automaticamente a outras provas objetivas. Concursos ou cargos comuns usam a nota mínima e a escala informadas pelo próprio edital.

## Versão 1.11.0

Em **Provas → Editar concurso**, selecione o cargo e abra **Estrutura de avaliação**. Cadastre a objetiva, a redação e os blocos previstos pelo edital. Vincule as matérias do conteúdo programático aos componentes correspondentes. O modelo de referência do TJ-SP é opcional e exige a conferência das matérias jurídicas e das modalidades previstas no edital.

Em **Regras**, configure mínimos por âmbito e modalidade, desempates ordenados e composição da nota. A simulação aceita notas na escala de cada avaliação. Fórmulas personalizadas usam notas A1, A2 e seguintes, parênteses e operações aritméticas.

Em **Análise e planejamento**, confira questões, pontuação ponderada, origem e participação das matérias. O tempo de uma parcela indeterminada pode ser repartido igualmente ou conforme proporções informadas. No modo estratégico, o sistema aplica fatores de eliminação e desempate acadêmico e normaliza o resultado dentro do orçamento da avaliação. No adaptativo, o fator adicional é 2 menos a proporção de acertos quando a amostra configurada está disponível. Com a composição pendente, a participação entre avaliações é provisória. Uma reserva explícita permite estudar a redação. Revise a proposta antes de gerar um novo ciclo ou agenda.

### Compatibilidade e distribuição

A versão 1.10.9 guardava grupos planos no JSON de cada cargo, dentro do SQLite. A versão 1.11.0 acrescenta uma árvore com identificadores próprios, critérios, modalidade, regras e configurações de distribuição. O editor lê grupos anteriores e os converte ao editar. O motor lê a estrutura vigente ao preparar uma proposta. Ao confirmar, o plano guarda a estrutura e as sessões usadas naquele momento. Na primeira abertura com um banco existente, o servidor usa a API de backup do SQLite para criar `antes-da-estrutura-v1.sqlite3` junto ao banco.

Código novo em `app/assessment.js` (cálculos), `app/assessment-editor.js` (cadastro e análise) e `build/test-assessment.cjs` (cenários matemáticos). A integração atualiza `app/server.py`, `app/painel.html`, `app/plan-flow.js`, `app/study-features.js`, `app/study-desk.js`, `app/dashboard.js` e `app/css/pages.css`. A distribuição atualiza `app/version.txt`, `Gerar_Instalador.ps1` e `Gerenciador de Estudo.spec`. Os testes de persistência e interface estão em `build/test-release.py` e `build/check-160.py`.

O desempenho adaptativo usa as quantidades de questões resolvidas e acertos informadas pelo estudante. A incidência histórica também é informada pelo estudante. Uma fórmula personalizada de nota permite simular o resultado, e a proporção de estudo entre avaliações pode ser ajustada separadamente.

## Versão 1.10.9

A interface usa Inter local, componentes compartilhados e confirmações com retorno de foco. O planejamento mantém as quatro etapas e o cálculo pela estrutura da prova.

Instalação por usuário no Windows 11 x64. O instalador cria atalhos na Área de Trabalho e no menu Iniciar e registra a desinstalação em Aplicativos instalados. O aplicativo funciona offline e abre em uma janela própria com WebView2. Depois da instalação, abra o Gerenciador pelo menu Iniciar, clique com o botão direito no ícone do Gerenciador na barra de tarefas e selecione **Fixar na barra de tarefas**.

Para atualizar, execute o instalador da versão mais nova. Ele usa a mesma identidade do instalador 1.0.0 e reaproveita a pasta registrada. Feche o painel antes da atualização para terminar o que estiver editando. Contas, concursos e progresso ficam em `%LOCALAPPDATA%\PainelConcursos\painel.sqlite3`, fora da pasta de instalação. A desinstalação mantém esses dados. Para copiar o banco aberto, use o mecanismo de backup do SQLite. O login serve para separar contas dentro do aplicativo. O SQLite permanece acessível à conta do Windows.

Em uma instalação nova, crie sua própria conta e depois entre com ela. Contas existentes continuam utilizando suas credenciais atuais. O aplicativo ainda aceita a troca de senha exigida pelas contas que já tinham essa configuração no banco.

## Publicação de versões

1. Edite o código e incremente `app/version.txt` no formato maior.menor.correção. Use correção para ajustes compatíveis, menor para funcionalidades compatíveis e maior para mudanças incompatíveis.
2. Em um ambiente Windows x64 com Python 3.12, PyInstaller 6.22.3, compilador C# do .NET Framework 4, SDK WebView2 x64 e Inno Setup 6, execute `.\Gerar_Instalador.ps1`. O script aceita `-Python` e `-InnoCompiler` para caminhos alternativos e retorna o SHA-256 do instalador gerado. Passe a pasta que contém os assemblies .NET Framework Core e WinForms e o WebView2Loader.dll x64 com -WebViewSdk. O runtime Evergreen do WebView2 deve estar instalado no Windows de destino.
3. Teste a instalação limpa e a atualização sobre a versão anterior com uma cópia de teste do banco. Arquive o instalador numerado com o código da mesma versão. Se o projeto passar a usar Git, publique cada versão com uma tag como `v1.1.0`.
4. Distribua o instalador numerado. O fluxo atual é manual e não exige servidor de atualização. Para um futuro atualizador, use um canal de distribuição HTTPS e assinatura de código. Para futuras alterações no SQLite, planeje migrações versionadas com backup antes de executá-las.

O instalador é para uso local e ainda não tem assinatura digital comercial.

## Recuperação de senha (1.1.1)

O cadastro mostra um código de recuperação. Guarde-o em local seguro. Em **Esqueci minha senha**, informe o email, o código e a nova senha. O código anterior é substituído após cada redefinição.

Para recuperar uma conta antiga ou emitir outro código, abra **Executar** (`Win+R`) na mesma conta do Windows em que usa o Gerenciador e execute:

```text
"%LOCALAPPDATA%\Programs\Gerenciador de Estudo\Gerenciador de Estudo.exe" --recovery-code "seu-email@exemplo.com"
```

Caso tenha escolhido uma pasta diferente na instalação, use o caminho do executável nessa pasta. Copie da janela somente os 32 caracteres do código e use-os em **Esqueci minha senha**. A emissão local substitui qualquer código anterior e mantém a senha em uso até a redefinição.

## Constância de estudo (1.3.0)

A faixa abaixo do menu mostra os dias mais recentes que cabem na janela. Cada dia conta uma vez, mesmo com vários registros. Estudos e revisões registrados contam em toda a conta, independentemente do filtro de concurso ou cargo.

O calendário ao lado de **Cargo** exibe os 12 meses do ano e permite escolher a data de início. **Usar primeiro registro** volta ao recorte automático. Dias futuros e anteriores ao início aparecem em cinza. A configuração é salva com o progresso da conta.

## Página Minha constância (1.4.0)

O link **Ver detalhes** na faixa abre a página dedicada de constância. O calendário alterna entre mês e ano. As duas visões respeitam o recorte configurado e ocupam a largura disponível da página.

## Dias planejados (1.5.0)

A faixa mostra o número do dia e a visão anual organiza os meses em três fileiras de quatro em janelas largas. Na seção **Dias planejados de estudo**, marque os dias da semana que fazem parte da rotina. Dias planejados sem registro aparecem em vermelho. Dias livres sem registro aparecem em cinza. Um registro deixa o dia verde, inclusive em dia livre. A seleção é salva na conta e aplicada ao período exibido.


## Planejamento, edital e cronômetro (1.6.0)

O menu permanece no topo. Em janelas estreitas, o botão à esquerda abre o menu sobre o painel. Histórico exibe 20 registros por página. Concursos permite buscar por nome e filtrar ativos e arquivados.

Em **Concursos**, adicione linhas ou use **Organizar texto colado** dentro de uma matéria. As setas ajustam recuo e posição. **Edital esquematizado** mostra o conteúdo, o progresso e o tempo registrado por tópico.

No cronômetro de tópico, use **Modo foco** para ampliar e **Registrar** para abrir o formulário de sempre. **Próximo** permite ajustar o tempo, salvar o tópico anterior e iniciar o seguinte do zero. Avançar mantém a marcação de conclusão independente. **Métricas** soma os registros por tópico e revisão. O cronômetro geral não participa desse total.

Em **Planejamento**, configure os dias, a disponibilidade diária e a distribuição semanal por concurso e cargo. Cadastre a estrutura da prova por questões e peso ou percentual, com os dados confirmados ou estimados. O ciclo usa a relevância, as pendências, as revisões e o tempo registrado. As metas diárias dos planos são distribuídas proporcionalmente à disponibilidade diária. **Métricas** mostra o tempo realizado e o percentual da meta, inclusive acima de 100%.

## Interface e planejamento (1.6.1)

A versão aparece na barra de título da janela do Windows. Em Planejamento, o resumo semanal mostra disponibilidade, horas destinadas aos concursos e saldo. **Minha semana** define o tempo por dia. **Meus planos** mostra os ciclos salvos, e **Criar plano** abre o formulário de concurso, tempo reservado e estrutura da prova.

## Painel inicial (1.7.0)

O Painel reúne tarefas de hoje, foco da semana, próximas provas e progresso por matéria. As tarefas de exemplo guardam a marcação na conta. As demais visualizações usam registros e concursos cadastrados quando disponíveis. Nova sessão abre o cronômetro geral, acessível em Matérias. O menu principal fica no topo e passa para a base em telas menores que 600 px.

## Fluxos de concurso e estudo (1.8.0)

**Provas** reúne o cadastro local. Cadastre a instituição e a edição, adicione o cargo de interesse e organize a estrutura de avaliação e o conteúdo programático. O percentual de cada bloco deriva da sua pontuação máxima e da nota geral. Etapas somente eliminatórias ficam fora desse cálculo.

**Estudo** seleciona um concurso e cargo e permite estudar livremente. **Planejamento** é opcional e oferece ciclo em fila ou agenda semanal. A configuração simples tem três etapas e a detalhada tem cinco. Use os horários e a duração definidos pelo estudante para gerar sessões. Dados anteriores de planejamento e registros continuam disponíveis. Replanejar gera a nova fila sem redefinir os registros de estudo.

**Painel** reúne tarefas pessoais, constância da semana, contagem regressiva para provas e tempo de estudo por período. A linha de meta usa a disponibilidade semanal atualmente cadastrada, aplicada ao período exibido.

## Área do plano e metas (1.9.0)

Em **Provas**, selecione o concurso e abra o cargo desejado para criar um plano pessoal. Os cadastros de concurso e cargo podem existir sem plano. Planejamentos salvos nas versões anteriores já aparecem na seleção de planos.

Em **Estudo**, o seletor do submenu limita a tela ao plano ativo. As abas mostram a prova, o edital e o ciclo ou agenda do plano. A coluna de sessões sugere o primeiro tópico pendente da matéria, se a sugestão automática estiver ativa. O cronômetro de sessão conta regressivamente quando detecta uma meta diária do planejamento. Sem tempo planejado para hoje, ele conta normalmente.

Em **Métricas**, use **Definir metas** para ativar os dias e indicar o tempo esperado. Os resultados comparam os registros com a meta semanal atual. O Painel também mostra o tempo registrado por plano no período selecionado.

## Organização da área de Estudo (1.9.1)

A faixa de Estudo agrupa plano, abas e cronômetro. As matérias ficam em lista vertical, com uma matéria aberta por vez na visualização geral. O filtro de matéria deixa os dados do conteúdo em foco e os indicadores continuam resumindo o plano inteiro.
#   g e r e n c i a d o r d e e s t u d o  
 