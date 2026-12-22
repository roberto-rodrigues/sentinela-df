# SENTINELA DF • LEONA.AI

Protótipo de consulta aos painéis públicos de saúde do Distrito Federal. Demonstração independente, sem vínculo de publicação oficial. Os assuntos da Ouvidoria usam dados simulados.

## Acesso

Abra index.html no navegador. No GitHub Pages, publique a raiz de main. A página funciona sem servidor Python, terminal ou chave de API. O repositório contém a amostra de voz e a extensão opcional com o código JavaScript e a documentação.

## Voz

O navegador seleciona uma voz feminina brasileira compatível. Se ela não estiver disponível, a aplicação usa áudios incorporados do Google TTS e do Kokoro. A pronúncia e a disponibilidade do reconhecimento de voz dependem do dispositivo. A fala e o ditado podem usar serviços externos. Evite inserir informações pessoais.

## Fontes e limitações

- Os painéis públicos de SRAG, UBS e alto custo são consultados sob demanda. As respostas exibem datas e indicam falhas. A ausência de saldo positivo na lista de UBS não comprova desabastecimento.
- Emergências tenta consultar a SES-DF e identifica a cópia histórica quando o acesso falha. O mapa oficial continua acessível. A extensão tem permissões específicas para consultar os painéis.
- A regulação usa o catálogo do MPDFT e uma cópia de 15 totais históricos de 23/11/2026 na página. A extensão consulta a fonte por procedimento. As contagens representam solicitações.
- A interpretação é por palavras-chave. Verifique os filtros e a posição divulgada pelo órgão antes de usar os dados. Não há acesso a sistemas internos do governo.

## Painéis da versão 10.2

Escolha um painel ou faça uma pergunta. O modo Ampliar dá mais espaço ao gráfico. Os filtros reorganizam o resultado carregado. Ouvir resposta repete a resposta original da LEONA.AI. Para renovar a consulta, refaça a pergunta.

- Emergências compara pacientes em espera por hospital ou especialidade. Clique nas barras para alternar o detalhamento.
- SRAG apresenta notificações por classificação e idade. Regiões são comparadas por incidência a cada 100 mil habitantes.
- Estoque UBS compara produtos por local ou locais por produto. Ao selecionar uma apresentação, consulte o saldo por local.
- Alto custo separa faltas, faltas simultâneas e programados sem estoque. Clique na farmácia para abrir os medicamentos.
- Ouvidoria usa uma amostra fictícia de seis regiões. Aumento e queda mostram diferenças absolutas entre as duas semanas. O destaque mostra o volume da segunda semana.
