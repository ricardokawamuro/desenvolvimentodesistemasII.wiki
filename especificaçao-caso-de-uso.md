<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ANDREI~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ANDREI~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{white-space:normal;}
.xl64
	{font-weight:700;
	vertical-align:middle;
	border:.5pt solid #757171;
	background:#D6DCE4;
	mso-pattern:black none;
	white-space:normal;}
.xl65
	{vertical-align:middle;
	border:.5pt solid #757171;
	background:#D6DCE4;
	mso-pattern:black none;
	white-space:normal;}
.xl66
	{border:.5pt solid #757171;
	background:#D6DCE4;
	mso-pattern:black none;
	white-space:normal;}
.xl67
	{vertical-align:middle;
	border-top:none;
	border-right:.5pt solid #D9D9D9;
	border-bottom:none;
	border-left:.5pt solid #D9D9D9;
	white-space:normal;}
.xl68
	{font-weight:700;
	vertical-align:middle;
	border:.5pt solid #757171;
	background:#D9E1F2;
	mso-pattern:black none;
	white-space:normal;}
.xl69
	{vertical-align:middle;
	border:.5pt solid #757171;
	background:#D9E1F2;
	mso-pattern:black none;
	white-space:normal;}
.xl70
	{border-top:none;
	border-right:.5pt solid #D9D9D9;
	border-bottom:none;
	border-left:.5pt solid #D9D9D9;
	white-space:normal;}
.xl71
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid #757171;
	background:#D9E1F2;
	mso-pattern:black none;
	white-space:normal;}
.xl72
	{font-weight:700;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid #757171;
	background:#D6DCE4;
	mso-pattern:black none;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Especificação   de caso de uso
--
Identificador | UC01
Nome | Localizar   Estacionamento Próximo
Atores | Principal:   Motorista, Waze
Sumário | Quando   um motorista deseja encontrar uma vaga de estacionamento, ele acessa o   sistema via Waze. O sistema processa a busca e exibe opções de   estacionamentos próximos, incluindo informações sobre preço, segurança e   disponibilidade.
Pré-condição | O   motorista deve estar autenticado no sistema. O GPS do dispositivo deve estar   ativado
Pós-condição | O   sistema exibe uma lista de estacionamentos disponíveis
Pontos de Inclusão |  
Pontos de Extensão |  
  |  
Fluxo   Principal
Ações do Ator | Ações   do Sistema
1.o motorista acessa o aplicativo e solicita uma busca de   estacionamento |  
  | 2. O sistema identifica a localização por   GPS
  | 3.o   sistema mostra uma lista de estacionamentos proximos com detalhes
4. o motorista seleciona um estacionamento |  
  | 5.   o sistema mostra informações detalhadas sobre o estacionamento selecionado
6.o motorista pode escolher reservar a vaga ou apenas ver onde   esta o estacionamento |  
  |  
7. se o motorista decidir ir ate o local, ele solicita a rota | o   sistema fornece o caminho ate o estacionamento
8. o motorista estacionou o carro | 8.   sistema encerrado
  |  
  |  
  |  
Fluxo   Alternativo: 5a. O GPS esta desligado
Ações do Ator | Ações   do Sistema
1. GPS do motorista não esta ativado | 1.o   sistema pede que o motorista coloque manualmente um endereço para fazer a   busca
  |  
  |  
  |  
Fluxo   de Exceção: 4a. Preço do item gerado pelo sistema não é o desejado (cliente   reclama que o valor é diferente do indicado na prateleira).
Ações do Ator | Ações   do Sistema
1.o motorista coloca manualmente um endereço | 1.o   sistema processa a busca e mostra a lista de estacionamentos próximos do   endreço colocado  manualmente



</body>

</html>
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ANDREI~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ANDREI~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{white-space:normal;}
.xl64
	{font-weight:700;
	vertical-align:middle;
	border:.5pt solid #757171;
	background:#D6DCE4;
	mso-pattern:black none;
	white-space:normal;}
.xl65
	{vertical-align:middle;
	border:.5pt solid #757171;
	background:#D6DCE4;
	mso-pattern:black none;
	white-space:normal;}
.xl66
	{border:.5pt solid #757171;
	background:#D6DCE4;
	mso-pattern:black none;
	white-space:normal;}
.xl67
	{vertical-align:middle;
	border-top:none;
	border-right:.5pt solid #D9D9D9;
	border-bottom:none;
	border-left:.5pt solid #D9D9D9;
	white-space:normal;}
.xl68
	{font-weight:700;
	vertical-align:middle;
	border:.5pt solid #757171;
	background:#D9E1F2;
	mso-pattern:black none;
	white-space:normal;}
.xl69
	{vertical-align:middle;
	border:.5pt solid #757171;
	background:#D9E1F2;
	mso-pattern:black none;
	white-space:normal;}
.xl70
	{border-top:none;
	border-right:.5pt solid #D9D9D9;
	border-bottom:none;
	border-left:.5pt solid #D9D9D9;
	white-space:normal;}
.xl71
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid #757171;
	background:#D9E1F2;
	mso-pattern:black none;
	white-space:normal;}
.xl72
	{font-weight:700;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid #757171;
	background:#D6DCE4;
	mso-pattern:black none;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Especificação   de caso de uso
--
Identificador | UC01
Nome | Localizar   Estacionamento Próximo
Atores | Principal:   Motorista, Waze
Sumário | Quando   um motorista deseja encontrar uma vaga de estacionamento, ele acessa o   sistema via Waze. O sistema processa a busca e exibe opções de   estacionamentos próximos, incluindo informações sobre preço, segurança e   disponibilidade.
Pré-condição | O   motorista deve estar autenticado no sistema. O GPS do dispositivo deve estar   ativado
Pós-condição | O   sistema exibe uma lista de estacionamentos disponíveis
Pontos de Inclusão |  
Pontos de Extensão |  
  |  
Fluxo   Principal
Ações do Ator | Ações   do Sistema
1.o motorista acessa o aplicativo e solicita uma busca de   estacionamento |  
  | 2. O sistema identifica a localização por   GPS
  | 3.o   sistema mostra uma lista de estacionamentos proximos com detalhes
4. o motorista seleciona um estacionamento |  
  | 5.   o sistema mostra informações detalhadas sobre o estacionamento selecionado
6.o motorista pode escolher reservar a vaga ou apenas ver onde   esta o estacionamento |  
  |  
7. se o motorista decidir ir ate o local, ele solicita a rota | o   sistema fornece o caminho ate o estacionamento
8. o motorista estacionou o carro | 8.   sistema encerrado
  |  
  |  
  |  
Fluxo   Alternativo: 5a. O GPS esta desligado
Ações do Ator | Ações   do Sistema
1. GPS do motorista não esta ativado | 1.o   sistema pede que o motorista coloque manualmente um endereço para fazer a   busca
  |  
  |  
  |  
Fluxo   de Exceção: 4a. Preço do item gerado pelo sistema não é o desejado (cliente   reclama que o valor é diferente do indicado na prateleira).
Ações do Ator | Ações   do Sistema
1.o motorista coloca manualmente um endereço | 1.o   sistema processa a busca e mostra a lista de estacionamentos próximos do   endreço colocado  manualmente



</body>

</html>
