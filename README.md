# SPINorPS5Tools

Ferramenta de bancada da **BM Labs** para analisar, editar e validar imagens SPI NOR de 2 MiB do PlayStation 5. As operações sobre arquivos são feitas localmente.

## Download

| Sistema | Pacote |
| --- | --- |
| Windows x64 | [Baixar ZIP](https://github.com/bmlabseletronics/SPINorPS5Tools/releases/latest/download/SPINorPS5Tools-Windows-x64.zip) |
| Linux x86-64 | [Baixar ZIP](https://github.com/bmlabseletronics/SPINorPS5Tools/releases/latest/download/SPINorPS5Tools-Linux-x86_64.zip) |

Extraia o ZIP inteiro. As pastas `assets` e `fws` ficam ao lado do executável. No Windows, abra `SPINorPS5Tools.exe`. No Linux, execute `./SPINorPS5Tools-linux-x86_64` em uma sessão gráfica X11 ou XWayland. Clique em **Continuar** na tela de abertura.

## Funcionalidades

- **Identificação e flags** — edite os dados de identificação e as flags da NOR. O programa exporta as alterações para uma nova imagem.
- **Southbridge e USB PDC** — selecione a revisão do componente. O programa confere o pacote `.2bls` compatível com o firmware ativo e o aplica aos dois slots correspondentes.
- **Conversão HDMI** — gera uma cópia da NOR para a troca de Realtek RTD2175P por Panasonic MN864739 com um interposer compatível.
- **Validação e regeneração** — confira assinaturas, estrutura, hashes e entropia do dump. A regeneração combina a NVS atual com a de uma NOR doadora em três modos.
- **Diagnóstico EMC e UART** — consulte o cache de erros da NOR, limpe os códigos do dump salvando uma cópia, leia o histórico pelo leitor EMC conectado ou acompanhe a comunicação no terminal serial. O diagrama de ligação está disponível no menu.
- **Pacotes 2BLS e PUP** — monte e extraia contêineres SLB2 e extraia arquivos de PUPs já descriptografados.

## Apoie o projeto

Este programa nasceu na bancada, entre consoles quebrados e muita madrugada de teste — e é gratuito porque ferramenta boa de reparo tem que estar na mão de quem conserta, e não trancada atrás de uma licença cara.

Se ele te economizou horas de trabalho, ou trouxe de volta uma placa que você já tinha dado como perdida, considere apoiar o projeto. Cada contribuição vira placa para testar, código de erro novo mapeado e mais uma madrugada de desenvolvimento.

Sem cobrança e sem pressa: use à vontade, e bom trabalho na bancada.

Aponte o app do seu banco ou do PayPal para o código.

| Pix | PayPal |
| :---: | :---: |
| <img src="assets/pix.png" width="180" alt="QR code para doação via Pix"> | <img src="assets/paypal.png" width="180" alt="QR code para doação via PayPal"> |

Doar é opcional — todos os recursos funcionam de qualquer forma.

## Licença

© 2026 BM Labs — Software para Manutenção Eletrônica.  
Uso gratuito para técnicos e entusiastas. Redistribuição, revenda, modificação e engenharia reversa não autorizadas.

## Aviso

Este programa é fornecido "como está", sem garantia de qualquer tipo. Ele edita imagens SPI NOR e se comunica com consoles pela porta serial. A BM Labs não se responsabiliza por perda de dados, dano ao equipamento ou perda de garantia decorrentes do uso.
