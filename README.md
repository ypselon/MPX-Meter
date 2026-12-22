# MPX Meter · Yps Broadcast

**Monitorização e análise de emissões FM com RTL-SDR · v0.35**

O MPX Meter reúne receção FM, análise do sinal composto MPX, descodificação RDS, escuta estéreo e registo de medições numa aplicação para Windows. Permite acompanhar a modulação, a potência MPX, o piloto estéreo, a banda RDS e os espectros RF/MPX.

A aplicação funciona localmente, sem GNU Radio, Radioconda ou Python. A distribuição é portátil: extrair a pasta e abrir o executável. A versão **Standalone inclui o runtime .NET e não exige instalar o .NET no Windows**. A versão **Minimal** utiliza o runtime instalado. Para receber emissões reais, ambas requerem um recetor RTL-SDR com controlador USB adequado.

> Versão de monitorização em desenvolvimento. Os cálculos foram ensaiados com sinais sintéticos; a precisão em receção física ainda requer validação. As leituras não substituem um analisador de modulação calibrado.

## Novidades da v0.35

[Descarregar a v0.35 para Windows x64](https://github.com/ypselon/MPX-Meter/releases/tag/v0.35) · **Standalone** inclui o .NET. **Minimal** requer o .NET 8 Desktop Runtime x64.

### Diagnóstico RDS

Abra **Análise FM → RDS · Dados e qualidade → Grupos e diagnóstico**.

- **Estabilidade do PI** mostra quantos grupos válidos dos últimos 10 segundos correspondem ao PI confirmado. Compare esta percentagem com o BLER e a cobertura, sobretudo se houver poucos grupos.
- **Grupos RDS** apresenta contagem, percentagem, grupos por segundo, intervalo médio e tempo desde a última receção de cada tipo.
- **Constelação diferencial de 57 kHz** mostra a dispersão dos símbolos numa escala relativa.
- **Histórico RDS** conserva até 500 entradas com os primeiros valores e as alterações de PI, PS, RT, PTY, TP, TA, AF e CT. Exporte o CSV antes de mudar de frequência ou saltar para outra posição do WAV.
- **Autoteste RDS** verifica o descodificador com sinal sintético e ruído. A versão também melhora a atualização de RadioText e das frequências alternativas.

### Alarmes e gravação de excertos

A v0.35 tem **14 regras**. Em **Alarmística → Perfil de alarmes**, pode ativar três novas regras, desligadas por predefinição. Introduza o PI esperado em quatro dígitos hexadecimais, o tempo máximo sem alteração de RadioText ou o grupo RDS esperado de 0A a 15B. Se a estação emitir texto fixo, mantenha o alarme de RadioText desligado.

Em **Alarmística**, escolha **Pasta WAV** e ative a gravação por alarme em áudio L/R ou MPX. Cada excerto inclui até 30 segundos antes e 10 segundos depois da confirmação. Alarmes próximos podem partilhar um ficheiro de até 60 segundos. **Guardar últimos 30 s** permite guardar manualmente o sinal já acumulado. A gravação por alarme começa desligada.

## Novidades entre a v0.32 e a v0.34

A v0.34 reúne as funções desenvolvidas durante a etapa de testes v0.33 e a evolução posterior. O descritivo seguinte corresponde a funções já implementadas, não a uma lista de funcionalidades futuras.


### Interface e organização

- Quatro áreas principais: **Monitorização**, **Análise FM**, **Áudio · Gravação / Leitor** e **Alarmística**.
- A Análise FM reúne **Componentes MPX**, **Distribuição de modulação**, **Estéreo / Áudio**, **Loudness · LUFS**, **RDS · Dados e qualidade** e **Histórico de medições**.
- Indicador único **MONO/ESTÉREO** junto à frequência, baseado no sincronismo do piloto de 19 kHz. Fica sem leitura ativa ao parar, pausar ou deixar de receber amostras.
- Organização mais compacta dos dados RDS, RadioText com altura limitada e dados avançados na própria página.

### Modulação e componentes MPX

- Quatro espectros simultâneos, com larguras adaptadas à banda observada: **mono L+R (0–16 kHz)**, **estéreo L−R modulado (22–54 kHz)**, **piloto (18,5–19,5 kHz)** e **RDS (53–61 kHz)**.
- Medições RMS das componentes e análise da frequência do piloto, incluindo desvio face a 19 kHz, mínimo, máximo e dispersão numa janela de até 10 segundos.
- Distribuição estatística das amostras MPX em janelas de **1, 10 e 60 segundos**, com limiar ajustável e percentagens acima dos limites positivo, negativo e combinado.
- **Pico MPX retido**, com marca e leitura em kHz e percentagem. Duplo clique repõe os máximos sem reiniciar a janela de potência MPX.

### Estéreo, áudio e DE-MOD

- **Correlação L/R**, equilíbrio entre canais e medições RMS/pico das componentes **M=(L+R)/2** e **S=(L−R)/2**.
- **Goniómetro estéreo**, com escala automática ou manual, e espectros de áudio **L/R ou M/S**, com cursor de leitura e retenção FFT.
- Escuta seletiva **L/R, só L, só R, mono M ou diferença S**, sem alterar as medições ou a gravação.
- Novas leituras **DE-MOD L e R em %**: picos estimados de cada bloco de 100 ms, antes da desacentuação de 50 µs, com referência **100% = 75 kHz por canal**.

### Loudness, True Peak e LRA

- Loudness **momentânea M (400 ms)**, **curta S (3 s)** e **integrada I**, em LUFS, com máximo de M e tempo de medição.
- Gráficos M/S e I, histórico de até **10 minutos**, janelas de **30/120/600 segundos** e escala vertical ajustável.
- **True Peak L/R em dBTP**, com pico de cada bloco de 100 ms e máximo retido desde a última reposição, usando interpolação 4× a 192 kHz.
- **Loudness Range — LRA em LU**, com percentis P10/P95 e indicação provisória nos primeiros **60 segundos**. Aguarda janelas completas de 3 segundos e áudio elegível.
- Botão **Repor LUFS / TP / LRA**, sem reiniciar a aquisição nem a potência MPX. Estas medições usam o áudio após 50 µs e antes do volume de escuta.

### Gravação WAV e leitor MPX

- Gravação **WAV Áudio L/R**, estéreo PCM a **48 kHz/16 bits**.
- Gravação **WAV MPX completo**, mono float a **384 kHz/32 bits**, antes da descodificação estéreo, preservando áudio, piloto e RDS.
- Gravação independente de Ouvir/Silenciar e do volume, com estado REC, duração e indicação do ficheiro.
- **Leitor dos WAV MPX gravados pela aplicação**, com abrir, reproduzir, pausar, continuar, parar e mudar de posição.
- Nova análise MPX/RDS/áudio durante a reprodução, incluindo DE-MOD, LUFS, True Peak e LRA, sem necessidade de RTL-SDR ligada.
- Durante a reprodução, os valores RF/IQ não são apresentados como se existisse uma receção USB. Mudar de posição reinicia a análise correspondente.

### RDS: dados e qualidade

- Dados normais e avançados reunidos numa única subtab da Análise FM, incluindo identificação, texto, sinalização, RT+, EON, ODA, grupos/CRC e último grupo bruto.
- **BLER observado em 10 segundos**, cobertura dos blocos observados, perdas de sincronismo e tempos da primeira aquisição de PI, PS e RadioText.
- Cópia dos dados RDS, com texto recebido preservado na mudança de língua. O BLER é um indicador de blocos observados; não é BER.

### Alarmística

- Área dedicada a ocorrências, reconhecimento, perfil de alarmes e estatísticas.
- **11 regras configuráveis:** desvio MPX, potência MPX de 60 s, saturação I/Q, silêncio, perda de um canal, correlação negativa, ausência de piloto, ausência de RDS, BLER RDS, loudness S e pico de amostra de áudio.
- Limiares, ativação e tempos de confirmação ajustáveis; perfil guardado no ficheiro de configuração.
- Indicação visual e contagem de alarmes ativos, reconhecimento de ocorrências e registo de alterações de PI como informação.
- Exportação de **ocorrências em CSV** e **relatório HTML** com estatísticas, perfil e ocorrências da sessão.

### Histórico, exportações e receção

- **Histórico de medições**, na Análise FM, com até 10 minutos de potência MPX, pico, RMS L/R, correlação, loudness S e piloto; janelas de 30/60/120/600 segundos.
- Estatísticas de mínimo, média, máximo e tempo válido para as grandezas acompanhadas durante a sessão.
- Exportação do histórico em CSV e ampliação do CSV de medições com análise FM/RDS, DE-MOD, True Peak e LRA.
- Correção da ordem de configuração do ganho e dos AGCs após a sintonia, para evitar a perda dessas definições numa reinicialização do sintonizador.
- Os dados de sessão são mantidos em memória; devem ser exportados quando for necessário conservá-los depois de fechar ou reiniciar a aquisição.

**Distribuição da v0.35:** pacotes **Standalone** e **Minimal**, ambos com `MPX-Meter.exe`. A Standalone inclui o .NET; a Minimal requer .NET 8 Desktop Runtime x64. Mantêm-se RTL-SDR/WinUSB para receção real, português de Portugal e inglês internacional. Os pacotes de distribuição não incluem o código-fonte da aplicação nem configurações pessoais.

**Validação local:** 866 verificações automáticas, revisão da interface PT/EN e ensaios dos dois executáveis com gravação/reprodução MPX. True Peak e LRA foram ensaiados com reproduções sintéticas dos sinais descritos nas normas; o conjunto original completo da EBU não foi ensaiado.

## Imagens de referência da v0.32 e guia de utilização

As imagens seguintes referem-se à v0.32. O guia de utilização foi atualizado para a distribuição v0.35; a nova organização e as funções acrescentadas estão descritas acima.


Capturas da **v0.32 em modo Demonstração**, geradas pela própria aplicação. Os dados de estação e as medições mostrados são de um sinal sintético de teste, não de uma emissão recebida por antena. Os mesmos painéis estão disponíveis nas versões Standalone e Minimal.

### Painel principal

Sintonia, recetor RDS, modulação, espectros RF/MPX, áudio L/R e histórico de potência.

![Painel principal do MPX Meter v0.32 em demonstração](docs/images/mpx-meter-032-dashboard.png)

<details>
<summary>Ver detalhes RDS</summary>

Identificação PI/PS, RadioText, PTY, TP/TA, AF, CT, RT+ e diagnóstico dos grupos recebidos.

![Detalhes RDS do sinal de demonstração](docs/images/mpx-meter-032-rds.png)

</details>

<details>
<summary>Ver MPX Multiplex</summary>

Vista temporal do composto em janelas de 50 ms, disponível em Definições → Gráfico MPX.

![Forma de onda MPX Multiplex e restantes medidores](docs/images/mpx-meter-032-multiplex.png)

</details>

<details>
<summary>Ver Definições</summary>

Fonte, USB, saída de áudio, ganho/AGC, PPM, filtro RF, gráfico MPX, língua e arranque automático.

![Janela de Definições do MPX Meter](docs/images/mpx-meter-032-settings.png)

</details>

## Descarregar

Abrir a [Release v0.35](https://github.com/ypselon/MPX-Meter/releases/tag/v0.35) e escolher:

| Versão | .NET no computador | Pacote |
| --- | --- | --- |
| **Standalone** | **Não é necessário instalar .NET**; runtime incluído | [MPX-Meter-0.35-Standalone-Windows-x64.zip](https://github.com/ypselon/MPX-Meter/releases/download/v0.35/MPX-Meter-0.35-Standalone-Windows-x64.zip) · cerca de 67 MB |
| **Minimal** | Requer .NET 8 Desktop Runtime x64 instalado | [MPX-Meter-0.35-Minimal-Windows-x64.zip](https://github.com/ypselon/MPX-Meter/releases/download/v0.35/MPX-Meter-0.35-Minimal-Windows-x64.zip) |

**Standalone:** extrair para uma pasta e abrir **MPX-Meter.exe**. Manter juntos o EXE, `rtlsdr.dll` e `LICENSE`. O runtime está incluído no EXE; algumas bibliotecas são extraídas automaticamente para a pasta temporária do Windows no primeiro arranque.

**A RTL-SDR e o controlador WinUSB, preparado com Zadig, continuam necessários para receção real nas duas versões.** Standalone não significa ausência de controlador USB.

O repositório é público: os pacotes podem ser descarregados na página da Release. Os ficheiros automáticos “Source code” do GitHub são arquivos do conteúdo do repositório; para executar a app, escolher o ZIP **Standalone-Windows-x64** ou **Minimal-Windows-x64**.

## Requisitos

| Elemento | Necessário |
| --- | --- |
| Sistema operativo | Windows 10 ou 11, de 64 bits |
| Runtime | **Standalone:** incluído, sem instalação de .NET. **Minimal:** .NET 8 Desktop Runtime x64 instalado |
| Receção de rádio | RTL-SDR USB; modelo de referência: **RTL-SDR Blog V3** |
| Controlador USB | **WinUSB** na Interface 0 da RTL-SDR |
| Antena | Antena adequada à banda FM de 87,5–108 MHz |
| Escuta | Saída de áudio disponível no Windows |

Esta distribuição não é uma versão de 32 bits nem uma compilação para Windows 7. Outros modelos RTL-SDR não têm compatibilidade garantida nesta versão.

**Sem RTL-SDR é possível experimentar a interface em Demonstração**, mas não receber uma estação real. O funcionamento normal não exige ligação à Internet; os downloads iniciais exigem.

## 1. Runtime .NET: escolher a distribuição

**Standalone: saltar esta instalação.** O runtime .NET 8 e Windows Desktop Runtime estão incluídos. Não é necessário instalar o SDK nem o runtime no computador de utilização.

**Apenas para a versão Minimal:**


1. Aceder à [página oficial do .NET 8](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).
2. Na secção **.NET Desktop Runtime**, escolher **Windows x64**.
3. Instalar o runtime e voltar a abrir a aplicação.

Não é necessário instalar o SDK. O .NET Runtime simples, destinado a aplicações de consola, não substitui o Desktop Runtime exigido pela interface Windows.

## 2. Preparar a RTL-SDR com Zadig

**Zadig é a ferramenta de instalação; WinUSB é o controlador utilizado pela aplicação.** Se a RTL-SDR já funciona com WinUSB noutro programa SDR, este passo pode já estar concluído.

1. Ligar a RTL-SDR a uma porta USB e aguardar que o Windows a detete.
2. Fechar SDR#, SDRangel e outros programas que possam estar a utilizar o recetor.
3. Descarregar o Zadig do [site oficial](https://zadig.akeo.ie/) e executá-lo como administrador.
4. Ativar **Options → List All Devices**.
5. Selecionar **a RTL-SDR, Interface 0**. Pode aparecer como **Bulk-In, Interface (Interface 0)**, RTL2832U ou outra designação do dispositivo.
6. Confirmar cuidadosamente o dispositivo selecionado. Não escolher a Interface 1 nem periféricos como teclado, rato ou placa de som.
7. No campo do controlador a instalar, escolher **WinUSB**.
8. Carregar em **Install Driver** ou **Replace Driver**, conforme o estado atual, e aguardar a conclusão.

O Zadig altera o controlador do dispositivo selecionado: a identificação correta da RTL-SDR é essencial. Uma mudança de porta USB pode exigir nova verificação do controlador.

Consultar também o [guia do fabricante RTL-SDR](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/). O MPX Meter não instala nem altera controladores automaticamente.

## 3. Extrair e abrir a aplicação

Extrair o ZIP para uma pasta onde o utilizador tenha permissões de escrita. **Não executar diretamente dentro do ZIP.**

### Standalone — três ficheiros

Manter **MPX-Meter.exe**, **rtlsdr.dll** e **LICENSE** na mesma pasta e abrir **MPX-Meter.exe**. O ficheiro settings.xml é criado na utilização. Esta versão não necessita de .NET instalado. Não misturar ficheiros de distribuições diferentes.

### Minimal — cinco ficheiros

Manter estes cinco ficheiros juntos:

| Ficheiro | Função |
| --- | --- |
| `MPX-Meter.exe` | Arranque da aplicação |
| `MpxMeter.Desktop.dll` | Aplicação e processamento de sinal |
| `MpxMeter.Desktop.runtimeconfig.json` | Configuração do runtime .NET |
| `rtlsdr.dll` | Comunicação com a RTL-SDR |
| `LICENSE` | Licenças e avisos das dependências |

Abrir **MPX-Meter.exe**. Não é um executável único: as DLLs e o ficheiro runtimeconfig devem permanecer na mesma pasta. Não há instalador próprio; o runtime e o controlador USB são preparados separadamente.

## 4. Primeira receção

1. Ligar a antena à RTL-SDR.
2. Abrir a roda dentada **Definições**.
3. Em **Fonte**, selecionar **RTL-SDR USB**.
4. Carregar em **Procurar USB** e selecionar o recetor.
5. Configurar ganho/AGC, correção PPM e filtro RF, se necessário.
6. Escolher a saída de áudio e carregar em **Guardar e fechar**.
7. Na sintonia principal, introduzir a frequência da estação.
8. Carregar em **Iniciar**.
9. Aguardar a aquisição dos dados RDS e os **60 segundos** da janela de potência MPX.

RDS e leituras rápidas podem aparecer antes de completar os 60 segundos. A potência longa fica provisória enquanto a janela estiver incompleta.

### Experimentar sem recetor

Em **Definições → Fonte**, escolher **Demonstração**, guardar e carregar em **Iniciar**.

O sinal sintético inclui FM estéreo e RDS de teste: PI **8201**, PS **MPX DEMO** e RadioText de demonstração. Estas indicações não correspondem a uma emissão recebida por antena.

## Sintonia e controlo da receção

- Frequência de **87,50 a 108,00 MHz**, com duas casas decimais.
- **<< / >>:** descer/subir 1 MHz.
- **< / >:** descer/subir 100 kHz.
- O campo central também aceita escrita e confirmação com Enter.
- A sintonia pode mudar durante a receção. As alterações são agrupadas por um breve atraso e a aquisição é reaberta na nova configuração.
- Mudar frequência ou ganho interrompe brevemente o áudio e reinicia as medições, o RDS e a janela de 60 segundos.
- Para mudar fonte, dispositivo, PPM ou filtro, parar primeiro a receção.
- O indicador superior identifica o estado, sem repetir a frequência.

A sintonia RF fica indisponível em Demonstração e durante a reprodução WAV MPX.

## Painel Recetor RDS

O quadro principal apresenta o nome da estação, RadioText e os dados essenciais de identificação e sinalização.

| Campo | Significado |
| --- | --- |
| **PI** | Código hexadecimal de identificação do programa |
| **PS** | Nome de serviço RDS, até 8 caracteres |
| **RT / RadioText** | Texto emitido pela estação, como programa, artista ou título |
| **PTY / PTYN** | Tipo de programa e respetivo nome, quando transmitido |
| **TP / TA** | Serviço com informação de trânsito / anúncio de trânsito |
| **Música/Fala** | Sinalização M/S enviada pela estação |
| **CT** | Data, hora e informação de desfasamento horário recebidas por RDS |

A subtab **Análise FM → RDS · Dados e qualidade** disponibiliza ainda AF, DI, ECC, idioma, EON, identificação de aplicações ODA e dados RT+ suportados, quando presentes na emissão. Inclui estado de sincronismo, contagem de grupos e erros CRC. Os detalhes podem ser copiados com o botão **Copiar dados RDS**.

A informação depende do que a estação transmite e da qualidade da receção. Campos vazios ou parciais não significam necessariamente avaria. PS e RT podem precisar de vários grupos válidos para completar o texto.

### Medidores de receção

- **Canal · dBFS:** potência média de sinal e ruído após o filtro RF.
- **SNR · dB est.:** relação sinal/ruído estimada. Não é a SNR do áudio; estações adjacentes e ruído não uniforme podem afetar o resultado. Pode ficar sem leitura quando as referências não são válidas ou há clipping significativo.
- **I/Q total · dBFS:** energia global capturada antes da seleção de canal. Pode aumentar devido a outras estações presentes na captura.

Os níveis são relativos à escala digital, sem calibração em dBm. Não existe um valor I/Q universal que garanta boa receção.

## Modulação e potência MPX

MPX é o sinal composto demodulado, antes da desacentuação e da descodificação estéreo. Inclui áudio, piloto e RDS.

| Leitura | O que apresenta |
| --- | --- |
| **MPX 60 s** | Potência média móvel sobre 60 segundos, em dBr |
| **MPX 1 s** | Média de potência de um segundo; atualiza após cada segundo completo |
| **+Mod / −Mod** | Extremos positivo e negativo de cada bloco de 100 ms, em kHz e percentagem |
| **Pico** | Maior valor absoluto das duas polaridades no último segundo |
| **Piloto %** | Nível espectral do piloto de 19 kHz, em percentagem equivalente de ±75 kHz |
| **RDS % eq.** | Energia de 54–60 kHz convertida em percentagem de pico equivalente |
| **RMS** | Desvio eficaz do MPX num bloco de 100 ms |
| **Máx + / −** | Extremos por polaridade desde o início da sessão |
| **RDS kHz RMS** | Valor eficaz integrado na banda de 54–60 kHz |

**100% de modulação corresponde a ±75 kHz.** A referência de potência **0 dBr** corresponde a um seno com desvio de pico ±19 kHz, equivalente a cerca de **13,44 kHz RMS**. As médias de potência são calculadas em unidades lineares.

O RMS e os extremos de 100 ms não são médias de 60 segundos. Uma leitura elevada num bloco curto não determina, por si só, o resultado da janela longa.

O nível RDS equivalente inclui ruído e interferência nessa banda; não é o pico real da modulação RDS nem uma taxa de erros. O piloto e o RDS são estimativas espectrais.

## Gráficos

- **Espectro RF:** visualização da captura I/Q, com escala dBFS por bin e marca do canal sintonizado. Na receção real, o eixo mostra MHz; na demonstração, offsets em kHz.
- **Espectro MPX:** 0–60 kHz, com referências L+R, L−R, piloto a 19 kHz e RDS a 57 kHz.
- **MPX Multiplex:** forma de onda/envelope temporal do composto, em janelas de 50 ms e referências em ±75 kHz. Escolher em **Definições → Gráfico MPX**.
- **Potência MPX:** histórico de 120 segundos, com potência de 100 ms e média móvel de 60 segundos.
- **Áudio L/R:** medidores RMS e pico dos canais esquerdo e direito.

Nos espectros RF e MPX, **Mín.** ajusta o limite inferior entre **−120 e −40 dB**, em passos de 10. Os limites são independentes e guardados. Este ajuste muda apenas a escala visual; não aumenta o ganho nem altera as medições.

Os gráficos podem receber até 20 imagens por segundo; a fluidez efetiva depende do computador e do Windows.

## Ouvir a estação

1. Escolher a placa em **Definições → Saída de áudio**.
2. Iniciar a receção.
3. Ativar **Ouvir** na barra principal e ajustar o volume.
4. Usar **Silenciar** para desligar a escuta sem parar as medições.

A saída pode ser a predefinida do Windows ou uma placa selecionada. Pode ser alterada durante a escuta. O volume não altera a potência MPX nem o volume geral do Windows.

O áudio usa 48 kHz estéreo e desacentuação de 50 µs. O estado estéreo depende do sincronismo do piloto; sem sincronismo, a aplicação apresenta mono nos dois canais.

## Definições, ganho e configuração guardada

A roda dentada reúne fonte, USB, saída de áudio, ganho/AGC, ganho manual, PPM, filtro RF, vista MPX, língua e arranque automático.

- **Ganho:** Manual, Tuner AGC, RTL AGC ou Ambos AGC. O máximo manual do sintonizador fornecido é 49,6 dB; a app usa um valor suportado pelo dispositivo.
- **AGC:** regula automaticamente o ganho; não garante melhor SNR nem acrescenta ganho RF acima do máximo manual.
- **Filtro RF:** 320 ou 280 kHz. A opção mais estreita pode ajudar com canais adjacentes, mas também altera a resposta a modulações largas.
- **PPM:** correção do erro de frequência do recetor.
- **Língua:** Português (Portugal), por defeito, ou English (International). Os textos recebidos da estação mantêm o conteúdo original.
- **Iniciar receção ao abrir:** recupera e inicia a última fonte guardada; vem desligado por defeito.

A configuração é criada em **settings.xml**, junto do executável, e guardada ao fechar as Definições ou a aplicação. Inclui sintonia, ganho, áudio, vista, escalas e preferências. A configuração anterior fica em **settings.xml.bak**.

Se o USB guardado estiver indisponível, a app aguarda nova seleção. Ao atualizar para outra pasta, copiar o settings.xml anterior para conservar as preferências. Não partilhar esse ficheiro se não quiser divulgar a configuração pessoal.

## Registo CSV e diagnóstico

**Gravar CSV…** inicia um registo de medições e RDS, aproximadamente uma linha por segundo. **Fechar CSV** termina a gravação. A demonstração fica identificada no registo. Os campos rápidos registados representam o bloco de medição selecionado, não todos os blocos de 100 ms.

No rodapé:

- **I/Q:** nível digital global.
- **Clipping:** percentagem de pares I/Q próximos dos limites do ADC; 0% é possível e não exclui saturação analógica no sintonizador.
- **DSP:** tempo de processamento relativo à duração do sinal; não é a utilização global da CPU.
- **Janela:** progresso até completar os 60 segundos.

## Resolução de problemas

| Situação | Verificar |
| --- | --- |
| A aplicação não abre ou pede .NET | Extrair todo o ZIP. **Minimal:** instalar .NET 8 Desktop Runtime x64. **Standalone:** confirmar que abriu MPX-Meter.exe do pacote Standalone |
| RTL-SDR não aparece | Ligação USB, seleção do dispositivo, WinUSB na Interface 0 e **Procurar USB** |
| USB ocupado / erro ao iniciar | Fechar outros programas SDR que utilizem o recetor |
| Sinal fraco ou ruidoso | Antena, cabo, frequência e ganho/AGC; ganho máximo nem sempre dá a melhor receção |
| Sem som | Receção iniciada, **Ouvir** ativo, volume, placa selecionada e misturador do Windows |
| RDS incompleto | Aguardar mais grupos, melhorar receção e confirmar que a estação transmite RDS |
| MPX ainda provisório | Aguardar 60 segundos sem reiniciar sintonia/ganho |
| Valor muda face ao SDR# | Comparar ganho, AGCs, filtros, FFT e referências; dBFS/bin não é potência total |
| Preferências não ficam guardadas | Usar uma pasta com permissões de escrita |

## Âmbito e licenças

A app destina-se à monitorização FM. Ruído, multipercurso, canais adjacentes, saturação e filtros podem afetar os resultados. O zoom dos gráficos não calibra o recetor e uma janela de 60 segundos completa não certifica conformidade da emissão.

A identificação **Yps Broadcast** não constitui assinatura digital Authenticode. O pacote mínimo inclui os avisos e licenças no ficheiro **LICENSE**. Este repositório distribui o executável e documentação; o código-fonte da aplicação não está publicado aqui.

---

# English — MPX Meter · Yps Broadcast

**FM broadcast monitoring and analysis with RTL-SDR · v0.35**

MPX Meter combines FM reception, composite MPX signal analysis, RDS decoding, stereo listening and measurement logging in a Windows application. It displays modulation, MPX power, the stereo pilot, the RDS band and RF/MPX spectra.

The application runs locally without GNU Radio, Radioconda or Python. It is distributed as a portable folder: extract it and launch the executable. The **Standalone version includes the .NET runtime and does not require .NET to be installed on Windows**. The **Minimal** version uses an installed runtime. Both versions require an RTL-SDR receiver with the appropriate USB driver for actual broadcasts.

> This monitoring application is under development. Calculations have been tested with synthetic signals; accuracy during hardware reception still requires validation. Readings do not replace a calibrated modulation analyser.

## What's new in v0.35

[Download v0.35 for Windows x64](https://github.com/ypselon/MPX-Meter/releases/tag/v0.35) · **Standalone** includes .NET. **Minimal** requires the .NET 8 Desktop Runtime x64.

### RDS diagnostics

Open **FM Analysis → RDS → Groups & diagnostics**.

- **PI stability** shows how many valid groups received in the last 10 seconds match the confirmed PI. Check coverage and BLER alongside it, especially with few observations.
- **RDS groups** shows counts, percentages, groups per second, mean intervals and time since last reception for each type.
- The **57 kHz differential constellation** shows relative symbol dispersion.
- **RDS history** keeps up to 500 entries, including initial values and changes to PI, PS, RT, PTY, TP, TA, AF and CT. Export the CSV before retuning or seeking in a WAV file.
- The **RDS self-test** checks the decoder with synthetic modulation and noise. This release also improves RadioText and alternative frequency updates.

### Alarms and recording

Version 0.35 has **14 rules**. The three new rules are off by default. In the **Alarm profile**, enter the expected four-digit hexadecimal PI, the time without a new complete RadioText message or a required group from 0A to 15B. Leave the RadioText rule off for stations with static text.

Under **Alarms**, choose a **WAV folder** and enable L/R audio or MPX alarm recording. Each clip covers up to 30 seconds before confirmation and 10 seconds afterwards. Nearby alarms may share one file of up to 60 seconds. Use **Save last 30 s** to save the available history manually. Alarm recording is off by default.

## Changes from v0.32 to v0.34

Version 0.34 combines the features developed during the v0.33 testing stage and subsequent work. This section describes implemented features rather than a future roadmap.


### Interface and navigation

- Four main areas: **Monitoring**, **FM Analysis**, **Audio · Recording / Player** and **Alarms**.
- FM Analysis contains **MPX components**, **Modulation distribution**, **Stereo / Audio**, **Loudness · LUFS**, **RDS · Data and quality** and **Measurement history**.
- A single **MONO/STEREO** indicator beside the frequency follows 19 kHz pilot lock. It has no active reading while stopped, paused or receiving no new samples.
- More compact RDS presentation, bounded RadioText height and inline advanced data.

### Modulation and MPX components

- Four simultaneous spectra with widths adapted to their displayed bands: **mono L+R (0–16 kHz)**, **modulated stereo L−R (22–54 kHz)**, **pilot (18.5–19.5 kHz)** and **RDS (53–61 kHz)**.
- Component RMS measurements and pilot frequency analysis, including offset from 19 kHz, minimum, maximum and spread over up to 10 seconds.
- Statistical MPX sample distribution over **1, 10 and 60 seconds**, with an adjustable threshold and positive, negative and combined exceedance percentages.
- **Held MPX peak**, with a marker and kHz/percentage reading. Double-click resets the held maxima while keeping the MPX power window.

### Stereo, audio and DE-MOD

- **L/R correlation**, channel balance and RMS/sample-peak measurements for **M=(L+R)/2** and **S=(L−R)/2**.
- **Stereo goniometer** with automatic/manual scale and **L/R or M/S** audio spectra, a measurement cursor and FFT peak hold.
- Selective listening to **L/R, L only, R only, mono M or difference S**, independently of measurements and recording.
- **DE-MOD L and R percentages:** estimated peaks for each 100 ms block before 50 µs de-emphasis, with **100% = 75 kHz per channel**.

### Loudness, True Peak and LRA

- **Momentary M (400 ms)**, **Short-term S (3 s)** and **Integrated I** loudness in LUFS, with maximum M and measurement duration.
- M/S and I plots, up to **10 minutes** of history, **30/120/600-second** windows and adjustable display floors.
- **L/R True Peak in dBTP**, current 100 ms peaks and held maxima since reset, using 4× interpolation to 192 kHz.
- **Loudness Range — LRA in LU**, P10/P95 percentiles and a provisional indication during the first **60 seconds**. It waits for complete 3-second windows and eligible audio.
- **Reset LUFS / TP / LRA** keeps acquisition and MPX power running. These measurements use audio after 50 µs and before listening volume.

### WAV recording and MPX player

- **L/R audio WAV recording**, stereo PCM at **48 kHz/16 bit**.
- **Full composite MPX WAV recording**, mono float at **384 kHz/32 bit**, before stereo decoding, preserving audio, pilot and RDS.
- Recording independent of Listen/Mute and volume, with REC status, duration and file indication.
- **Player for the application's recorded MPX WAV files**, with open, play, pause, resume, stop and seeking.
- MPX/RDS/audio reanalysis during playback, including DE-MOD, LUFS, True Peak and LRA, without a connected RTL-SDR.
- RF/IQ values are unavailable during file playback. Seeking resets the corresponding analysis.

### RDS data and quality

- Standard and advanced data in a single FM Analysis subtab: identification, text, signalling, RT+, EON, ODA, group/CRC counts and the last raw group.
- **Observed 10-second BLER**, observation coverage, synchronization losses and first acquisition times for PI, PS and RadioText.
- Copy RDS data while preserving received text across language changes. Observed block error rate is not BER.

### Alarms

- Dedicated events, acknowledgement, alarm profile and statistics area.
- **11 configurable rules:** MPX deviation, 60-second MPX power, I/Q clipping, silence, one-channel loss, negative correlation, pilot loss, RDS loss, RDS BLER, short-term loudness and audio sample peak.
- Adjustable thresholds, enabled states and confirmation times; the profile is saved with settings.
- Visual active-alarm indication/count, acknowledgement and informational PI-change events.
- **Event CSV** and **HTML reports** containing session statistics, the profile and retained events.

### History, exports and reception

- **Measurement history** under FM Analysis, with up to 10 minutes of MPX power, peak, L/R RMS, correlation, short-term loudness and pilot; 30/60/120/600-second windows.
- Session minimum, average, maximum and valid-time statistics for monitored quantities.
- History CSV export and additional measurement CSV fields for FM/RDS analysis, DE-MOD, True Peak and LRA.
- Corrected gain/AGC configuration order after tuning so tuner reinitialization does not discard those settings.
- Session data is kept in memory; export it to retain it after closing or restarting acquisition.

**v0.35 distribution:** **Standalone** and **Minimal** packages, both launched through `MPX-Meter.exe`. Standalone includes .NET; Minimal requires .NET 8 Desktop Runtime x64. RTL-SDR/WinUSB remain necessary for live reception. Portuguese (Portugal) and English (International) remain available. Distribution packages contain no application source code or personal settings.

**Local validation:** 866 automatic checks, PT/EN interface review and recording/MPX playback checks on both executables. True Peak and LRA were tested with synthetic recreations of the specified signals; the complete original EBU test set was not tested.

## v0.32 reference screenshots and user guide

The following images show v0.32. The user guide has been updated for v0.35; its new layout and additional features are described above.


Screenshots of **v0.32 in Demo mode**, generated by the application itself. Station data and readings shown come from a synthetic test signal, not an over-the-air broadcast. The same panels are available in both Standalone and Minimal versions. These captures show the Portuguese interface; English (International) can be selected in Settings.

### Main dashboard

Tuning, receiver RDS, modulation, RF/MPX spectra, audio L/R and power history.

![MPX Meter v0.32 main dashboard in Demo mode](docs/images/mpx-meter-032-dashboard.png)

<details>
<summary>View RDS details</summary>

PI/PS identification, RadioText, PTY, TP/TA, AF, CT, RT+ and received-group diagnostics.

![RDS details from the demonstration signal](docs/images/mpx-meter-032-rds.png)

</details>

<details>
<summary>View MPX Multiplex</summary>

Time-domain composite waveform in 50 ms windows, selectable under Settings → MPX graph.

![MPX Multiplex waveform and other meters](docs/images/mpx-meter-032-multiplex.png)

</details>

<details>
<summary>View Settings</summary>

Source, USB, audio output, gain/AGC, PPM, RF filter, MPX graph, language and automatic start.

![MPX Meter Settings window](docs/images/mpx-meter-032-settings.png)

</details>

## Download

Open [Release v0.35](https://github.com/ypselon/MPX-Meter/releases/tag/v0.35) and choose:

| Version | .NET on the computer | Package |
| --- | --- | --- |
| **Standalone** | **No .NET installation required**; runtime included | [MPX-Meter-0.35-Standalone-Windows-x64.zip](https://github.com/ypselon/MPX-Meter/releases/download/v0.35/MPX-Meter-0.35-Standalone-Windows-x64.zip) · approximately 67 MB |
| **Minimal** | Requires an installed .NET 8 Desktop Runtime x64 | [MPX-Meter-0.35-Minimal-Windows-x64.zip](https://github.com/ypselon/MPX-Meter/releases/download/v0.35/MPX-Meter-0.35-Minimal-Windows-x64.zip) |

**Standalone:** extract to a folder and open **MPX-Meter.exe**. Keep the EXE, `rtlsdr.dll` and `LICENSE` together. The runtime is included in the EXE; some libraries are automatically extracted to the Windows temporary folder on first launch.

**Both versions still require an RTL-SDR and the WinUSB driver, prepared using Zadig, for actual reception.** Standalone does not remove the USB driver requirement.

This repository is public: packages can be downloaded from the Release page. GitHub's automatic “Source code” files are archives of the repository contents; to run the application, choose the **Standalone-Windows-x64** or **Minimal-Windows-x64** ZIP.

## Requirements

| Item | Requirement |
| --- | --- |
| Operating system | 64-bit Windows 10 or 11 |
| Runtime | **Standalone:** included, no .NET installation. **Minimal:** installed .NET 8 Desktop Runtime x64 |
| Radio reception | RTL-SDR USB; reference model: **RTL-SDR Blog V3** |
| USB driver | **WinUSB** on the RTL-SDR's Interface 0 |
| Antenna | An antenna suitable for the 87.5–108 MHz FM band |
| Listening | An available Windows audio output |

This distribution is neither a 32-bit version nor a Windows 7 build. Compatibility with other RTL-SDR models is not guaranteed in this version.

**Without an RTL-SDR, you can explore the interface in Demo mode**, but cannot receive an actual station. Normal operation does not require an Internet connection; initial downloads do.

## 1. .NET runtime: choose your distribution

**Standalone: skip this installation.** The .NET 8 and Windows Desktop runtimes are included. Neither the SDK nor the runtime needs to be installed on the computer running the application.

**For the Minimal version only:**


1. Visit the [official .NET 8 download page](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).
2. Under **.NET Desktop Runtime**, select **Windows x64**.
3. Install the runtime and reopen the application.

The SDK is not required. The standard .NET Runtime intended for console applications does not replace the Desktop Runtime required by the Windows interface.

## 2. Prepare the RTL-SDR using Zadig

**Zadig is the installation tool; WinUSB is the driver used by the application.** If the RTL-SDR already works with WinUSB in another SDR program, this step may already be complete.

1. Connect the RTL-SDR to a USB port and wait for Windows to detect it.
2. Close SDR#, SDRangel and any other application that may be using the receiver.
3. Download Zadig from its [official website](https://zadig.akeo.ie/) and run it as administrator.
4. Enable **Options → List All Devices**.
5. Select **the RTL-SDR, Interface 0**. It may appear as **Bulk-In, Interface (Interface 0)**, RTL2832U or another device name.
6. Carefully verify the selected device. Do not select Interface 1 or peripherals such as your keyboard, mouse or sound card.
7. Select **WinUSB** as the driver to install.
8. Click **Install Driver** or **Replace Driver**, depending on the current configuration, and wait for completion.

Zadig changes the driver of the selected device: correctly identifying the RTL-SDR is essential. Moving the receiver to another USB port may require checking the driver again.

See also the [RTL-SDR manufacturer's guide](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/). MPX Meter does not install or change drivers automatically.

## 3. Extract and launch the application

Extract the ZIP to a folder where your user account has write permission. **Do not run the application from inside the ZIP.**

### Standalone — three files

Keep **MPX-Meter.exe**, **rtlsdr.dll** and **LICENSE** in the same folder and open **MPX-Meter.exe**. The settings.xml file is created during use. This version requires no .NET installation. Do not mix files from different distributions.

### Minimal — five files

Keep these five files together:

| File | Purpose |
| --- | --- |
| `MPX-Meter.exe` | Application launcher |
| `MpxMeter.Desktop.dll` | Application and signal processing |
| `MpxMeter.Desktop.runtimeconfig.json` | .NET runtime configuration |
| `rtlsdr.dll` | RTL-SDR communication |
| `LICENSE` | Dependency licences and notices |

Open **MPX-Meter.exe**. This is not a single-file executable: the DLLs and runtimeconfig file must remain in the same folder. There is no application installer; the runtime and USB driver are installed separately.

## 4. First reception

1. Connect the antenna to the RTL-SDR.
2. Open **Settings** using the gear icon.
3. Set **Source** to **RTL-SDR USB**.
4. Click **Find USB** and select the receiver.
5. Configure gain/AGC, PPM correction and the RF filter if needed.
6. Select the audio output and click **Save and close**.
7. Enter the station frequency in the main tuning field.
8. Click **Start**.
9. Allow time for RDS acquisition and for the **60-second** MPX power window to fill.

RDS and short-term readings may appear before the 60 seconds have elapsed. The long-term power reading remains provisional until the window is complete.

### Try it without a receiver

Under **Settings → Source**, select **Demo**, save and click **Start**.

The synthetic signal includes stereo FM and test RDS: PI **8201**, PS **MPX DEMO** and demonstration RadioText. These readings do not represent an over-the-air broadcast.

## Tuning and reception controls

- Frequency range: **87.50 to 108.00 MHz**, displayed with two decimal places.
- **<< / >>:** tune down/up by 1 MHz.
- **< / >:** tune down/up by 100 kHz.
- The central field also accepts typed values, confirmed with Enter.
- Tuning can change during reception. Changes are combined over a short delay before acquisition reopens with the new configuration.
- Changing frequency or gain briefly interrupts audio and resets measurements, RDS and the 60-second window.
- Stop reception before changing the source, device, PPM correction or filter.
- The header indicator shows reception status without repeating the frequency.

RF tuning is unavailable in Demo mode and during MPX WAV playback.

## Receiver RDS panel

The main panel shows the station name, RadioText and essential identification and signalling data.

| Field | Meaning |
| --- | --- |
| **PI** | Programme Identification code in hexadecimal |
| **PS** | RDS Programme Service name, up to 8 characters |
| **RT / RadioText** | Text transmitted by the station, such as programme, artist or title |
| **PTY / PTYN** | Programme type and programme type name, when transmitted |
| **TP / TA** | Traffic programme service / traffic announcement |
| **Music/Speech** | M/S signalling transmitted by the station |
| **CT** | Date, time and local time offset information received through RDS |

The **FM Analysis → RDS · Data and quality** subtab also provides AF, DI, ECC, language, EON, ODA application identification and supported RT+ data when present in the broadcast. It includes synchronisation status, group counts and CRC errors. Use **Copy RDS data** to copy the decoded details.

Available information depends on the station's transmission and reception quality. Empty or partial fields do not necessarily indicate a fault. PS and RT may require several valid groups to complete the text.

### Reception meters

- **Channel · dBFS:** average signal-plus-noise power after the RF filter.
- **SNR · dB est.:** estimated signal-to-noise ratio. This is not audio SNR; adjacent stations and non-uniform noise can affect the result. The reading may be unavailable when reference bands are invalid or significant clipping occurs.
- **I/Q total · dBFS:** overall captured energy before channel selection. Other stations within the capture can increase this value.

Levels are relative to digital full scale and are not calibrated in dBm. There is no universal I/Q level that guarantees good reception.

## MPX modulation and power

MPX is the demodulated composite signal before de-emphasis and stereo decoding. It includes audio, the pilot and RDS.

| Reading | What it displays |
| --- | --- |
| **MPX 60 s** | Moving average power over 60 seconds, in dBr |
| **MPX 1 s** | One-second average power, updated after each complete second |
| **+Mod / −Mod** | Positive and negative extremes within each 100 ms block, in kHz and percent |
| **Peak** | Largest absolute value of either polarity over the last second |
| **Pilot %** | Spectral level of the 19 kHz pilot, expressed as an equivalent percentage of ±75 kHz |
| **RDS % eq.** | Energy from 54–60 kHz converted to an equivalent peak percentage |
| **RMS** | RMS MPX deviation within a 100 ms block |
| **Max + / −** | Extremes by polarity since the session started |
| **RDS kHz RMS** | RMS level integrated over the 54–60 kHz band |

**100% modulation corresponds to ±75 kHz.** The **0 dBr** power reference is a sine wave producing ±19 kHz peak deviation, equivalent to approximately **13.44 kHz RMS**. Power averages are calculated in linear units.

RMS and 100 ms extremes are not 60-second averages. A high reading in a short block does not, by itself, determine the long-term window result.

The equivalent RDS level includes noise and interference in that band; it is not the actual peak of the modulated RDS signal or an error rate. Pilot and RDS levels are spectral estimates.

## Graphs

- **RF spectrum:** I/Q capture displayed in dBFS per bin, with a tuned-channel marker. During actual reception, the frequency axis uses MHz; Demo uses offsets in kHz.
- **MPX spectrum:** 0–60 kHz, with L+R, L−R, 19 kHz pilot and 57 kHz RDS references.
- **MPX Multiplex:** time-domain composite waveform/envelope in 50 ms windows, with ±75 kHz references. Select it under **Settings → MPX graph**.
- **MPX power:** 120 seconds of history showing 100 ms power and the 60-second moving average.
- **Audio L/R:** RMS and peak meters for the left and right channels.

In both RF and MPX spectra, **Min.** adjusts the lower display limit from **−120 to −40 dB**, in 10 dB steps. Limits are independent and saved. This changes only the visual scale; it does not increase gain or alter measurements.

Graphs can receive up to 20 frames per second; actual smoothness depends on the computer and Windows.

## Listen to the station

1. Select the sound device under **Settings → Audio output**.
2. Start reception.
3. Enable **Listen** in the main bar and adjust the volume.
4. Use **Mute** to stop listening without stopping measurements.

Output can use the Windows default or a selected sound device. It can be changed while listening. Volume does not affect MPX power or the Windows master volume.

Audio uses 48 kHz stereo with 50 µs de-emphasis. Stereo status depends on pilot synchronisation; without synchronisation, the application provides mono audio on both channels.

## Settings, gain and saved configuration

The gear icon provides source, USB device, audio output, gain/AGC mode, manual gain, PPM correction, RF filter, MPX view, language and automatic start settings.

- **Gain:** Manual, Tuner AGC, RTL AGC or Both AGC. The supplied tuner's maximum manual gain is 49.6 dB; the application selects a value supported by the device.
- **AGC:** adjusts gain automatically; it does not guarantee better SNR or provide additional RF gain above the manual maximum.
- **RF filter:** 320 or 280 kHz. The narrower option may help with adjacent channels, but also changes the response to wide modulation.
- **PPM:** corrects the receiver's frequency error.
- **Language:** Portuguese (Portugal), the default, or English (International). Received station text retains its original content.
- **Start reception on opening:** restores and starts the last saved source; disabled by default.

Configuration is created in **settings.xml** beside the executable and saved when closing Settings or the application. It includes tuning, gain, audio, view, scales and preferences. The previous configuration is kept in **settings.xml.bak**.

If the saved USB device is unavailable, the application waits for a new selection. When updating to another folder, copy the previous settings.xml to retain preferences. Do not share this file if you do not want to disclose your personal configuration.

## CSV logging and diagnostics

**Record CSV…** starts a measurement and RDS log, approximately one row per second. **Close CSV** stops logging. Demo mode is identified in the log. Logged short-term fields represent the selected measurement block, not every 100 ms block.

The footer displays:

- **I/Q:** overall digital level.
- **Clipping:** percentage of I/Q pairs near ADC limits; 0% is possible and does not rule out analogue tuner overload.
- **DSP:** processing time relative to signal duration; this is not overall CPU usage.
- **Window:** progress towards the complete 60-second window.

## Troubleshooting

| Situation | What to check |
| --- | --- |
| Application does not open or requests .NET | Extract the entire ZIP. **Minimal:** install .NET 8 Desktop Runtime x64. **Standalone:** ensure you opened MPX-Meter.exe from the Standalone package |
| RTL-SDR is not listed | USB connection, device selection, WinUSB on Interface 0 and **Find USB** |
| USB busy / error when starting | Close other SDR programs using the receiver |
| Weak or noisy signal | Antenna, cable, frequency and gain/AGC; maximum gain does not always give the best reception |
| No sound | Reception started, **Listen** enabled, volume, selected sound device and Windows mixer |
| Incomplete RDS | Wait for more groups, improve reception and confirm the station transmits RDS |
| MPX remains provisional | Allow 60 seconds without restarting tuning/gain |
| Readings differ from SDR# | Compare gain, AGCs, filters, FFT and references; dBFS/bin is not total power |
| Preferences are not saved | Use a folder with write permission |

## Scope and licences

The application is intended for FM monitoring. Noise, multipath, adjacent channels, overload and filters can affect results. Graph zoom does not calibrate the receiver, and a complete 60-second window does not certify broadcast compliance.

The **Yps Broadcast** name does not constitute an Authenticode digital signature. The minimal package includes notices and licences in **LICENSE**. This repository distributes the executable and documentation; the application's source code is not published here.
