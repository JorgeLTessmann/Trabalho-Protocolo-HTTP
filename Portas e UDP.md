# Nome: Jorge Luiz Tessmann
## Sites Escolhidos
- https://site.ienh.com.br/home/
- https://g1.globo.com/
- https://www.canva.com/

# Perguntas

### 1.1. Qual é a porta de destino que se repete em todas as linhas? Que protocolo de aplicação usa essa porta?
443, o protocolo sendo HTTPS

---

### 1.2. Copie três portas locais (do seu computador). Em qual faixa de portas elas caem? Quem escolheu esses números: você, o navegador ou o sistema operacional?
```
  TCP    10.10.11.20:62637      172.217.162.162:443    ESTABLISHED
  TCP    10.10.11.20:62640      18.67.130.113:443      ESTABLISHED
  TCP    10.10.11.20:62660      151.101.66.49:443      ESTABLISHED
```
#### Elas caem na faixa de portas dinâmicas/efêmeras (62637, 62640, 62660). Sendo o sistema operacional que escolheu esses numeros automaticamente.

---

### 1.3. Todas as linhas têm a mesma porta de destino, 443. Quando um segmento chega da Internet para o seu computador, como o sistema operacional sabe para qual socket entregá-lo? Responda usando os quatro valores que identificam uma conexão TCP. Se você encontrou duas linhas com o mesmo endereço externo, use-as como exemplo; se não encontrou, use duas linhas quaisquer.

#### O sistema operacional sabe para qual socket entregar o segmento utilizando a 4-tupla que identifica de forma única uma conexão TCP, identificando IP de origem, Porta de origem, IP de destino, Porta de destino.

---

### 2.1. Anote duas linhas: o endereço local e a porta de cada uma. (Podem aparecer também linhas com o endereço IP da sua própria máquina, como 192.168.0.10; nesta pergunta, foque em 0.0.0.0 e 127.0.0.1.) Alguma escuta em 0.0.0.0? Alguma escuta em 127.0.0.1? Se não houver nenhuma em 127.0.0.1, registre isso.

#### Linha 1: Endereço local 0.0.0.0:135 (escutando em todas as interfaces).

#### Linha 2: Endereço local 127.0.0.1:51449 (escutando apenas na interface de loopback local).

#### Sim, aparecem serviços escutando tanto em 0.0.0.0 quanto em 127.0.0.1 no meu computador.

---

### 2.2. Qual é a diferença entre um serviço que escuta em 127.0.0.1 e um que escuta em 0.0.0.0? Qual deles pode ser alcançado por outras máquinas da rede?

#### A diferença é que o endereço 127.0.0.1 (loopback) restringe o acesso ao serviço estritamente para a própria máquina (localhost), impedindo que qualquer outro dispositivo acesse. Já o 0.0.0.0 indica que o serviço está escutando em todas as interfaces de rede do computador.
#### O serviço que escuta em 0.0.0.0 pode ser alcançado por outras máquinas da rede (dependendo do firewall), enquanto o de 127.0.0.1 fica totalmente isolado internamente.

---

### 3.1. pedido chegou a alguma máquina? Por que ele foi recusado?

#### Sim, o pacote chegou até a própria máquina local. O pacote chegou à camada de transporte, mas o sistema operacional verificou que nenhum processo (socket) estava escutando na porta 5555. Ai, como não há um serviço aguardando conexões ali, o sistema rejeita a tentativa enviando uma resposta de erro

---

### 3.2. Qual é a diferença entre esse erro e um erro de tempo esgotado (timeout) ao conectar?

#### A conexão recusada ocorre quando a máquina de destino foi alcançada, mas o serviço/porta específico não está ativo, gerando uma resposta imediata de recusa. Já o timeout ocorre quando a máquina de destino sequer responde, fazendo o cliente ficar esperando até esgotar o tempo limite sem obter nenhum sinal de volta.
---

### 4.1 Nas linhas UDP aparece ESTABLISHED ou LISTENING? Segundo o material, o UDP estabelece conexão antes de enviar dados? Ele guarda alguma informação de estado por cliente?

#### Nas linhas UDP não aparece ESTABLISHED nem LISTENING, pois o UDP é um protocolo sem conexão. Não, O UDP não estabelece nenhuma conexão prévia antes de enviar os dados. Não guarda estado, Ele não mantém nenhuma informação de estado sobre os clientes ou conexões.

---

### 4.2 O DNS usa UDP. Por que o DNS prefere UDP a TCP?

#### O DNS prefere o UDP porque as consultas e respostas costumam ser pacotes muito pequenos que cabem em um único datagrama. Com o UDP, evita-se a sobrecarga de abrir e fechar uma conexão , tornando as consultas muito mais rápidas e leves.

---

### 4.3 Segundo a tabela "Quem usa o quê", a Web pode rodar sobre UDP com o HTTP/3. Se o UDP não garante entrega, como o HTTP/3 consegue ser confiável?

#### Embora o protocolo de transporte base (UDP) não garanta a entrega, o HTTP/3 implementa sua própria camada de controle de confiabilidade e ordenação de pacotes diretamente na aplicação (utilizando o protocolo QUIC), garantindo assim a entrega correta dos dados.

---
# Comandos Usados

### Codigo Usado:
```
hostname
```
### Resultado
```
PCjorge
```

### Codigo Usado:
```
Get-Date
```
### Resultado
```
quinta-feira, 15 de outubro de 2026 14:18:57
```

### Codigo Usado:
```
netstat -n | findstr /C:":443"
```
### Resultado
```
  TCP    10.10.11.20:49172      162.19.102.238:443     ESTABLISHED
  TCP    10.10.11.20:49207      172.217.30.102:443     TIME_WAIT
  TCP    10.10.11.20:49306      172.217.30.99:443      ESTABLISHED
  TCP    10.10.11.20:49313      172.217.162.2:443      TIME_WAIT
  TCP    10.10.11.20:49336      172.217.29.194:443     TIME_WAIT
  TCP    10.10.11.20:49337      172.217.29.227:443     ESTABLISHED
  TCP    10.10.11.20:49376      172.217.116.4:443      ESTABLISHED
  TCP    10.10.11.20:49413      172.217.162.162:443    ESTABLISHED
  TCP    10.10.11.20:49440      172.217.29.33:443      ESTABLISHED
  TCP    10.10.11.20:49448      35.211.123.155:443     ESTABLISHED
  TCP    10.10.11.20:49512      44.221.2.112:443       ESTABLISHED
  TCP    10.10.11.20:49514      20.184.175.8:443       TIME_WAIT
  TCP    10.10.11.20:49554      142.251.152.119:443    ESTABLISHED
  TCP    10.10.11.20:49671      172.217.30.227:443     ESTABLISHED
  TCP    10.10.11.20:49811      142.250.78.142:443     TIME_WAIT
  TCP    10.10.11.20:49830      142.250.219.225:443    TIME_WAIT
  TCP    10.10.11.20:49889      74.119.117.62:443      TIME_WAIT
  TCP    10.10.11.20:49892      34.120.133.55:443      ESTABLISHED
  TCP    10.10.11.20:49922      40.116.110.236:443     CLOSE_WAIT
  TCP    10.10.11.20:49927      216.239.34.157:443     TIME_WAIT
  TCP    10.10.11.20:49966      172.217.28.130:443     ESTABLISHED
  TCP    10.10.11.20:50077      34.36.128.68:443       ESTABLISHED
  TCP    10.10.11.20:50193      199.38.167.130:443     ESTABLISHED
  TCP    10.10.11.20:50216      104.16.102.112:443     ESTABLISHED
  TCP    10.10.11.20:50235      23.20.106.91:443       ESTABLISHED
  TCP    10.10.11.20:50329      132.145.205.224:443    ESTABLISHED
  TCP    10.10.11.20:50346      172.217.162.174:443    ESTABLISHED
  TCP    10.10.11.20:50356      23.192.57.42:443       ESTABLISHED
  TCP    10.10.11.20:50440      172.217.162.166:443    ESTABLISHED
  TCP    10.10.11.20:50454      172.217.29.174:443     TIME_WAIT
  TCP    10.10.11.20:50525      136.68.107.79:443      ESTABLISHED
  TCP    10.10.11.20:50644      172.217.30.33:443      ESTABLISHED
  TCP    10.10.11.20:50689      172.217.162.2:443      TIME_WAIT
  TCP    10.10.11.20:50694      104.20.23.13:443       ESTABLISHED
  TCP    10.10.11.20:50695      142.250.219.193:443    ESTABLISHED
  TCP    10.10.11.20:50771      104.18.2.135:443       ESTABLISHED
  TCP    10.10.11.20:50791      34.111.130.7:443       ESTABLISHED
  TCP    10.10.11.20:50840      142.251.134.40:443     ESTABLISHED
  TCP    10.10.11.20:50870      172.217.29.194:443     ESTABLISHED
  TCP    10.10.11.20:50906      104.16.102.112:443     ESTABLISHED
  TCP    10.10.11.20:51102      35.186.154.107:443     ESTABLISHED
  TCP    10.10.11.20:51150      74.119.117.12:443      TIME_WAIT
  TCP    10.10.11.20:51170      104.18.21.114:443      ESTABLISHED
  TCP    10.10.11.20:51301      142.250.219.234:443    ESTABLISHED
  TCP    10.10.11.20:51329      174.137.133.49:443     ESTABLISHED
  TCP    10.10.11.20:51362      142.250.22.94:443      ESTABLISHED
  TCP    10.10.11.20:51461      142.250.219.225:443    ESTABLISHED
  TCP    10.10.11.20:51463      186.192.83.7:443       ESTABLISHED
  TCP    10.10.11.20:51551      172.217.30.33:443      TIME_WAIT
  TCP    10.10.11.20:51592      172.217.162.170:443    ESTABLISHED
  TCP    10.10.11.20:51767      35.211.164.225:443     ESTABLISHED
  TCP    10.10.11.20:51818      34.199.199.46:443      ESTABLISHED
  TCP    10.10.11.20:51841      172.217.162.2:443      TIME_WAIT
  TCP    10.10.11.20:51847      56.126.102.184:443     ESTABLISHED
  TCP    10.10.11.20:52033      104.18.32.146:443      ESTABLISHED
  TCP    10.10.11.20:52065      38.105.184.7:443       TIME_WAIT
  TCP    10.10.11.20:52160      13.227.207.14:443      ESTABLISHED
  TCP    10.10.11.20:52296      104.36.113.38:443      ESTABLISHED
  TCP    10.10.11.20:52302      216.239.36.181:443     ESTABLISHED
  TCP    10.10.11.20:52421      82.145.213.8:443       ESTABLISHED
  TCP    10.10.11.20:52432      34.107.254.252:443     ESTABLISHED
  TCP    10.10.11.20:52481      74.119.117.62:443      TIME_WAIT
  TCP    10.10.11.20:52492      104.18.41.41:443       ESTABLISHED
  TCP    10.10.11.20:52533      104.18.21.157:443      ESTABLISHED
  TCP    10.10.11.20:52646      172.217.28.162:443     ESTABLISHED
  TCP    10.10.11.20:52684      142.250.79.193:443     ESTABLISHED
  TCP    10.10.11.20:52697      104.36.113.23:443      ESTABLISHED
  TCP    10.10.11.20:52708      34.102.146.192:443     ESTABLISHED
  TCP    10.10.11.20:52712      172.217.162.162:443    TIME_WAIT
  TCP    10.10.11.20:52836      216.239.32.178:443     ESTABLISHED
  TCP    10.10.11.20:52873      142.251.0.95:443       TIME_WAIT
  TCP    10.10.11.20:52943      68.67.160.75:443       TIME_WAIT
  TCP    10.10.11.20:52982      172.217.29.194:443     ESTABLISHED
  TCP    10.10.11.20:52993      142.250.0.188:443      ESTABLISHED
  TCP    10.10.11.20:52996      172.172.255.216:443    ESTABLISHED
  TCP    10.10.11.20:53008      186.192.81.62:443      ESTABLISHED
  TCP    10.10.11.20:53040      216.19.192.1:443       ESTABLISHED
  TCP    10.10.11.20:53047      104.19.219.32:443      ESTABLISHED
  TCP    10.10.11.20:53063      192.178.234.94:443     ESTABLISHED
  TCP    10.10.11.20:53175      34.199.199.46:443      ESTABLISHED
  TCP    10.10.11.20:53245      64.233.186.154:443     ESTABLISHED
  TCP    10.10.11.20:53280      74.119.117.47:443      TIME_WAIT
  TCP    10.10.11.20:53307      192.208.210.226:443    TIME_WAIT
  TCP    10.10.11.20:53443      64.233.190.139:443     ESTABLISHED
  TCP    10.10.11.20:53452      172.66.166.23:443      ESTABLISHED
  TCP    10.10.11.20:53469      34.160.169.60:443      ESTABLISHED
  TCP    10.10.11.20:53502      172.217.117.4:443      ESTABLISHED
  TCP    10.10.11.20:53564      172.64.150.63:443      ESTABLISHED
  TCP    10.10.11.20:53605      34.160.158.95:443      ESTABLISHED
  TCP    10.10.11.20:53626      172.217.162.2:443      ESTABLISHED
  TCP    10.10.11.20:53654      34.49.91.78:443        ESTABLISHED
  TCP    10.10.11.20:53687      104.18.35.171:443      ESTABLISHED
  TCP    10.10.11.20:53705      136.115.181.159:443    ESTABLISHED
  TCP    10.10.11.20:53782      34.49.91.78:443        ESTABLISHED
  TCP    10.10.11.20:53787      142.251.0.95:443       ESTABLISHED
  TCP    10.10.11.20:53877      142.251.133.195:443    ESTABLISHED
  TCP    10.10.11.20:53897      35.190.80.1:443        TIME_WAIT
  TCP    10.10.11.20:53961      35.174.162.90:443      ESTABLISHED
  TCP    10.10.11.20:54003      64.233.190.188:443     ESTABLISHED
  TCP    10.10.11.20:54029      216.183.117.125:443    ESTABLISHED
  TCP    10.10.11.20:54068      172.217.162.2:443      ESTABLISHED
  TCP    10.10.11.20:54083      172.217.30.227:443     ESTABLISHED
  TCP    10.10.11.20:54095      186.192.81.44:443      ESTABLISHED
  TCP    10.10.11.20:54132      2.17.45.229:443        ESTABLISHED
  TCP    10.10.11.20:54159      104.26.14.229:443      TIME_WAIT
  TCP    10.10.11.20:54188      172.66.164.11:443      ESTABLISHED
  TCP    10.10.11.20:54192      35.212.59.62:443       ESTABLISHED
  TCP    10.10.11.20:54297      18.67.162.100:443      ESTABLISHED
  TCP    10.10.11.20:54335      142.251.129.67:443     ESTABLISHED
  TCP    10.10.11.20:54338      172.217.162.162:443    ESTABLISHED
  TCP    10.10.11.20:54448      104.18.26.193:443      ESTABLISHED
  TCP    10.10.11.20:54523      151.101.1.229:443      ESTABLISHED
  TCP    10.10.11.20:54558      35.190.80.1:443        ESTABLISHED
  TCP    10.10.11.20:54566      200.152.173.205:443    ESTABLISHED
  TCP    10.10.11.20:54603      57.144.232.1:443       TIME_WAIT
  TCP    10.10.11.20:54636      104.36.113.107:443     ESTABLISHED
  TCP    10.10.11.20:54655      34.36.216.150:443      ESTABLISHED
  TCP    10.10.11.20:54826      172.217.29.238:443     ESTABLISHED
  TCP    10.10.11.20:54853      150.171.110.36:443     ESTABLISHED
  TCP    10.10.11.20:54856      34.49.91.78:443        ESTABLISHED
  TCP    10.10.11.20:54885      216.200.232.253:443    ESTABLISHED
  TCP    10.10.11.20:54908      142.250.219.206:443    ESTABLISHED
  TCP    10.10.11.20:54913      151.101.176.157:443    ESTABLISHED
  TCP    10.10.11.20:54957      142.250.22.94:443      ESTABLISHED
  TCP    10.10.11.20:55014      185.167.164.40:443     ESTABLISHED
  TCP    10.10.11.20:55047      185.167.164.52:443     ESTABLISHED
  TCP    10.10.11.20:55052      172.217.162.170:443    ESTABLISHED
  TCP    10.10.11.20:55064      34.96.105.8:443        ESTABLISHED
  TCP    10.10.11.20:55067      140.238.191.76:443     ESTABLISHED
  TCP    10.10.11.20:55091      172.64.152.243:443     ESTABLISHED
  TCP    10.10.11.20:55279      172.217.30.102:443     ESTABLISHED
  TCP    10.10.11.20:55284      64.233.190.139:443     TIME_WAIT
  TCP    10.10.11.20:55289      35.244.154.8:443       ESTABLISHED
  TCP    10.10.11.20:55293      172.217.162.170:443    TIME_WAIT
  TCP    10.10.11.20:55330      35.211.202.130:443     ESTABLISHED
  TCP    10.10.11.20:55351      142.251.153.119:443    ESTABLISHED
  TCP    10.10.11.20:55397      216.239.36.181:443     ESTABLISHED
  TCP    10.10.11.20:55440      157.240.226.13:443     ESTABLISHED
  TCP    10.10.11.20:55533      192.178.234.94:443     ESTABLISHED
  TCP    10.10.11.20:55559      192.208.210.226:443    TIME_WAIT
  TCP    10.10.11.20:55617      172.64.152.243:443     ESTABLISHED
  TCP    10.10.11.20:55634      64.233.190.139:443     ESTABLISHED
  TCP    10.10.11.20:55662      13.227.207.108:443     ESTABLISHED
  TCP    10.10.11.20:55704      172.217.115.4:443      TIME_WAIT
  TCP    10.10.11.20:55714      35.241.1.16:443        ESTABLISHED
  TCP    10.10.11.20:55723      172.217.30.74:443      TIME_WAIT
  TCP    10.10.11.20:55747      23.204.115.215:443     ESTABLISHED
  TCP    10.10.11.20:55800      186.192.91.9:443       TIME_WAIT
  TCP    10.10.11.20:55816      142.251.134.33:443     ESTABLISHED
  TCP    10.10.11.20:55817      104.20.30.142:443      ESTABLISHED
  TCP    10.10.11.20:55851      64.233.186.94:443      ESTABLISHED
  TCP    10.10.11.20:55929      74.119.117.39:443      TIME_WAIT
  TCP    10.10.11.20:55950      35.208.249.213:443     ESTABLISHED
  TCP    10.10.11.20:55959      110.238.82.182:443     ESTABLISHED
  TCP    10.10.11.20:55965      38.99.107.14:443       ESTABLISHED
  TCP    10.10.11.20:56087      34.160.203.103:443     ESTABLISHED
  TCP    10.10.11.20:56140      172.217.29.232:443     ESTABLISHED
  TCP    10.10.11.20:56181      142.250.219.194:443    ESTABLISHED
  TCP    10.10.11.20:56182      192.208.210.226:443    TIME_WAIT
  TCP    10.10.11.20:56185      216.22.16.65:443       TIME_WAIT
  TCP    10.10.11.20:56212      35.214.135.16:443      TIME_WAIT
  TCP    10.10.11.20:56396      34.117.166.11:443      ESTABLISHED
  TCP    10.10.11.20:56400      129.213.104.6:443      ESTABLISHED
  TCP    10.10.11.20:56462      34.149.50.64:443       ESTABLISHED
  TCP    10.10.11.20:56464      23.41.247.115:443      ESTABLISHED
  TCP    10.10.11.20:56577      64.233.190.138:443     TIME_WAIT
  TCP    10.10.11.20:56620      142.250.79.202:443     ESTABLISHED
  TCP    10.10.11.20:56636      172.217.162.2:443      ESTABLISHED
  TCP    10.10.11.20:56741      104.36.113.107:443     TIME_WAIT
  TCP    10.10.11.20:56759      104.26.14.229:443      ESTABLISHED
  TCP    10.10.11.20:56868      34.107.254.252:443     ESTABLISHED
  TCP    10.10.11.20:56877      172.217.112.4:443      TIME_WAIT
  TCP    10.10.11.20:56919      172.217.162.161:443    ESTABLISHED
  TCP    10.10.11.20:57111      172.217.28.138:443     TIME_WAIT
  TCP    10.10.11.20:57235      186.192.83.7:443       ESTABLISHED
  TCP    10.10.11.20:57308      35.190.39.111:443      ESTABLISHED
  TCP    10.10.11.20:57333      15.197.193.217:443     ESTABLISHED
  TCP    10.10.11.20:57348      70.42.32.191:443       ESTABLISHED
  TCP    10.10.11.20:57387      186.192.91.9:443       TIME_WAIT
  TCP    10.10.11.20:57514      151.101.2.132:443      ESTABLISHED
  TCP    10.10.11.20:57530      8.28.7.84:443          ESTABLISHED
  TCP    10.10.11.20:57533      35.212.120.65:443      ESTABLISHED
  TCP    10.10.11.20:57536      64.233.186.101:443     ESTABLISHED
  TCP    10.10.11.20:57559      172.217.29.194:443     ESTABLISHED
  TCP    10.10.11.20:57574      172.217.192.84:443     ESTABLISHED
  TCP    10.10.11.20:57584      74.119.117.62:443      TIME_WAIT
  TCP    10.10.11.20:57734      142.251.155.119:443    ESTABLISHED
  TCP    10.10.11.20:57755      142.250.79.193:443     ESTABLISHED
  TCP    10.10.11.20:57765      142.251.150.119:443    TIME_WAIT
  TCP    10.10.11.20:57770      172.217.117.4:443      ESTABLISHED
  TCP    10.10.11.20:57834      64.233.190.84:443      TIME_WAIT
  TCP    10.10.11.20:57852      172.217.28.138:443     TIME_WAIT
  TCP    10.10.11.20:57941      35.227.252.103:443     ESTABLISHED
  TCP    10.10.11.20:57963      18.211.232.152:443     ESTABLISHED
  TCP    10.10.11.20:58170      142.250.219.194:443    ESTABLISHED
  TCP    10.10.11.20:58176      82.145.213.8:443       ESTABLISHED
  TCP    10.10.11.20:58177      162.159.141.246:443    TIME_WAIT
  TCP    10.10.11.20:58251      35.244.0.250:443       ESTABLISHED
  TCP    10.10.11.20:58267      3.219.63.132:443       ESTABLISHED
  TCP    10.10.11.20:58363      142.251.156.119:443    ESTABLISHED
  TCP    10.10.11.20:58413      140.238.191.76:443     ESTABLISHED
  TCP    10.10.11.20:58415      142.251.153.119:443    ESTABLISHED
  TCP    10.10.11.20:58421      104.16.102.112:443     TIME_WAIT
  TCP    10.10.11.20:58486      200.240.236.141:443    ESTABLISHED
  TCP    10.10.11.20:58500      172.217.116.4:443      ESTABLISHED
  TCP    10.10.11.20:58581      34.111.113.62:443      ESTABLISHED
  TCP    10.10.11.20:58651      142.251.128.155:443    ESTABLISHED
  TCP    10.10.11.20:58712      104.16.102.112:443     ESTABLISHED
  TCP    10.10.11.20:58780      34.118.72.152:443      ESTABLISHED
  TCP    10.10.11.20:58804      142.251.156.119:443    ESTABLISHED
  TCP    10.10.11.20:58880      216.183.117.125:443    ESTABLISHED
  TCP    10.10.11.20:58908      2.17.45.236:443        ESTABLISHED
  TCP    10.10.11.20:58915      172.217.30.227:443     ESTABLISHED
  TCP    10.10.11.20:58926      142.251.154.4:443      ESTABLISHED
  TCP    10.10.11.20:58991      207.65.37.179:443      ESTABLISHED
  TCP    10.10.11.20:59010      34.98.64.218:443       ESTABLISHED
  TCP    10.10.11.20:59100      172.217.172.174:443    ESTABLISHED
  TCP    10.10.11.20:59103      150.171.29.10:443      ESTABLISHED
  TCP    10.10.11.20:59122      162.159.141.246:443    TIME_WAIT
  TCP    10.10.11.20:59164      35.198.44.170:443      ESTABLISHED
  TCP    10.10.11.20:59185      200.152.173.204:443    ESTABLISHED
  TCP    10.10.11.20:59187      172.217.192.84:443     ESTABLISHED
  TCP    10.10.11.20:59285      142.251.133.194:443    ESTABLISHED
  TCP    10.10.11.20:59313      64.233.190.84:443      ESTABLISHED
  TCP    10.10.11.20:59322      57.144.233.32:443      TIME_WAIT
  TCP    10.10.11.20:59422      2.17.45.236:443        ESTABLISHED
  TCP    10.10.11.20:59461      172.217.114.4:443      TIME_WAIT
  TCP    10.10.11.20:59559      142.250.219.206:443    TIME_WAIT
  TCP    10.10.11.20:59610      172.217.162.170:443    ESTABLISHED
  TCP    10.10.11.20:59632      142.250.15.94:443      ESTABLISHED
  TCP    10.10.11.20:59682      216.19.192.2:443       ESTABLISHED
  TCP    10.10.11.20:59723      142.250.22.94:443      ESTABLISHED
  TCP    10.10.11.20:59767      34.96.105.8:443        ESTABLISHED
  TCP    10.10.11.20:59779      35.186.253.211:443     ESTABLISHED
  TCP    10.10.11.20:59795      172.217.29.234:443     ESTABLISHED
  TCP    10.10.11.20:59828      172.217.162.2:443      TIME_WAIT
  TCP    10.10.11.20:59907      186.192.91.9:443       TIME_WAIT
  TCP    10.10.11.20:59987      108.138.14.114:443     ESTABLISHED
  TCP    10.10.11.20:60011      192.184.68.254:443     ESTABLISHED
  TCP    10.10.11.20:60032      104.16.103.112:443     ESTABLISHED
  TCP    10.10.11.20:60064      172.217.162.161:443    TIME_WAIT
  TCP    10.10.11.20:60073      142.250.219.206:443    ESTABLISHED
  TCP    10.10.11.20:60090      104.16.103.112:443     ESTABLISHED
  TCP    10.10.11.20:60142      142.250.78.142:443     ESTABLISHED
  TCP    10.10.11.20:60143      23.216.161.45:443      ESTABLISHED
  TCP    10.10.11.20:60174      142.251.133.206:443    TIME_WAIT
  TCP    10.10.11.20:60253      104.16.103.112:443     ESTABLISHED
  TCP    10.10.11.20:60321      35.211.202.130:443     ESTABLISHED
  TCP    10.10.11.20:60323      23.193.118.11:443      ESTABLISHED
  TCP    10.10.11.20:60352      172.217.29.46:443      TIME_WAIT
  TCP    10.10.11.20:60373      172.217.30.74:443      ESTABLISHED
  TCP    10.10.11.20:60452      57.144.66.1:443        ESTABLISHED
  TCP    10.10.11.20:60559      207.65.37.179:443      TIME_WAIT
  TCP    10.10.11.20:60585      64.233.190.139:443     ESTABLISHED
  TCP    10.10.11.20:60712      34.199.199.46:443      ESTABLISHED
  TCP    10.10.11.20:60765      142.250.79.202:443     ESTABLISHED
  TCP    10.10.11.20:60898      172.217.115.4:443      TIME_WAIT
  TCP    10.10.11.20:60901      142.250.0.136:443      ESTABLISHED
  TCP    10.10.11.20:60951      172.217.29.194:443     ESTABLISHED
  TCP    10.10.11.20:60999      172.217.28.130:443     ESTABLISHED
  TCP    10.10.11.20:61003      216.239.38.21:443      TIME_WAIT
  TCP    10.10.11.20:61011      207.65.37.179:443      TIME_WAIT
  TCP    10.10.11.20:61070      216.239.38.21:443      TIME_WAIT
  TCP    10.10.11.20:61134      92.123.8.81:443        ESTABLISHED
  TCP    10.10.11.20:61193      151.101.1.229:443      ESTABLISHED
  TCP    10.10.11.20:61229      34.39.144.219:443      ESTABLISHED
  TCP    10.10.11.20:61245      186.192.83.7:443       ESTABLISHED
  TCP    10.10.11.20:61324      216.183.117.126:443    ESTABLISHED
  TCP    10.10.11.20:61365      34.199.199.46:443      ESTABLISHED
  TCP    10.10.11.20:61378      104.17.24.14:443       ESTABLISHED
  TCP    10.10.11.20:61460      172.217.30.74:443      ESTABLISHED
  TCP    10.10.11.20:61513      142.250.0.188:443      ESTABLISHED
  TCP    10.10.11.20:61537      172.217.30.145:443     ESTABLISHED
  TCP    10.10.11.20:61612      142.250.18.94:443      ESTABLISHED
  TCP    10.10.11.20:61652      64.233.186.157:443     TIME_WAIT
  TCP    10.10.11.20:61661      52.97.78.114:443       TIME_WAIT
  TCP    10.10.11.20:61662      52.97.78.114:443       TIME_WAIT
  TCP    10.10.11.20:61692      186.192.83.34:443      ESTABLISHED
  TCP    10.10.11.20:61757      142.250.219.206:443    ESTABLISHED
  TCP    10.10.11.20:61848      172.217.117.4:443      TIME_WAIT
  TCP    10.10.11.20:61853      91.134.35.217:443      ESTABLISHED
  TCP    10.10.11.20:61889      157.240.226.13:443     ESTABLISHED
  TCP    10.10.11.20:61934      172.217.30.227:443     ESTABLISHED
  TCP    10.10.11.20:62124      34.128.150.31:443      ESTABLISHED
  TCP    10.10.11.20:62163      142.250.219.194:443    ESTABLISHED
  TCP    10.10.11.20:62181      172.217.30.238:443     ESTABLISHED
  TCP    10.10.11.20:62271      64.233.190.84:443      ESTABLISHED
  TCP    10.10.11.20:62294      35.211.7.4:443         ESTABLISHED
  TCP    10.10.11.20:62342      162.159.141.246:443    TIME_WAIT
  TCP    10.10.11.20:62405      92.123.8.194:443       ESTABLISHED
  TCP    10.10.11.20:62435      108.177.123.84:443     TIME_WAIT
  TCP    10.10.11.20:62489      35.209.27.23:443       ESTABLISHED
  TCP    10.10.11.20:62579      74.119.117.57:443      TIME_WAIT
  TCP    10.10.11.20:62630      150.171.110.36:443     ESTABLISHED
  TCP    10.10.11.20:62637      172.217.162.162:443    ESTABLISHED
  TCP    10.10.11.20:62640      18.67.130.113:443      ESTABLISHED
  TCP    10.10.11.20:62660      151.101.66.49:443      ESTABLISHED
  TCP    10.10.11.20:62670      216.22.16.65:443       TIME_WAIT
  TCP    10.10.11.20:62737      64.181.178.53:443      ESTABLISHED
  TCP    10.10.11.20:62746      34.36.133.20:443       ESTABLISHED
  TCP    10.10.11.20:62847      150.171.27.10:443      ESTABLISHED
  TCP    10.10.11.20:62865      44.206.91.5:443        ESTABLISHED
  TCP    10.10.11.20:62919      13.227.110.84:443      ESTABLISHED
  TCP    10.10.11.20:62999      72.28.123.110:443      TIME_WAIT
  TCP    10.10.11.20:63004      172.217.162.2:443      TIME_WAIT
  TCP    10.10.11.20:63020      162.159.141.246:443    TIME_WAIT
  TCP    10.10.11.20:63027      57.144.232.1:443       ESTABLISHED
  TCP    10.10.11.20:63038      172.217.29.166:443     TIME_WAIT
  TCP    10.10.11.20:63058      35.212.100.6:443       ESTABLISHED
  TCP    10.10.11.20:63142      186.192.83.34:443      ESTABLISHED
  TCP    10.10.11.20:63145      216.239.34.157:443     TIME_WAIT
  TCP    10.10.11.20:63164      104.36.113.107:443     TIME_WAIT
  TCP    10.10.11.20:63199      74.119.117.39:443      TIME_WAIT
  TCP    10.10.11.20:63255      108.138.14.37:443      ESTABLISHED
  TCP    10.10.11.20:63305      172.217.30.138:443     ESTABLISHED
  TCP    10.10.11.20:63345      34.160.203.103:443     TIME_WAIT
  TCP    10.10.11.20:63430      162.159.141.246:443    TIME_WAIT
  TCP    10.10.11.20:63433      142.251.150.2:443      ESTABLISHED
  TCP    10.10.11.20:63453      64.233.190.84:443      ESTABLISHED
  TCP    10.10.11.20:63502      172.172.255.216:443    ESTABLISHED
  TCP    10.10.11.20:63537      35.190.80.1:443        TIME_WAIT
  TCP    10.10.11.20:63585      172.217.29.232:443     ESTABLISHED
  TCP    10.10.11.20:63604      172.217.119.4:443      ESTABLISHED
  TCP    10.10.11.20:63669      207.65.37.179:443      TIME_WAIT
  TCP    10.10.11.20:63705      172.217.29.238:443     TIME_WAIT
  TCP    10.10.11.20:63731      57.144.232.1:443       TIME_WAIT
  TCP    10.10.11.20:63749      142.250.0.119:443      ESTABLISHED
  TCP    10.10.11.20:63775      207.65.37.179:443      TIME_WAIT
  TCP    10.10.11.20:63785      104.18.32.146:443      TIME_WAIT
  TCP    10.10.11.20:63812      52.104.69.25:443       TIME_WAIT
  TCP    10.10.11.20:63819      100.63.91.133:443      ESTABLISHED
  TCP    10.10.11.20:63894      110.238.82.182:443     ESTABLISHED
  TCP    10.10.11.20:63923      162.159.140.229:443    ESTABLISHED
  TCP    10.10.11.20:64041      185.184.8.90:443       ESTABLISHED
  TCP    10.10.11.20:64093      89.207.18.202:443      ESTABLISHED
  TCP    10.10.11.20:64123      142.251.133.198:443    ESTABLISHED
  TCP    10.10.11.20:64301      104.16.79.73:443       ESTABLISHED
  TCP    10.10.11.20:64302      186.192.91.9:443       TIME_WAIT
  TCP    10.10.11.20:64328      34.96.70.87:443        ESTABLISHED
  TCP    10.10.11.20:64360      172.217.30.227:443     ESTABLISHED
  TCP    10.10.11.20:64368      216.239.38.21:443      TIME_WAIT
  TCP    10.10.11.20:64400      192.178.234.95:443     ESTABLISHED
  TCP    10.10.11.20:64493      186.192.91.9:443       TIME_WAIT
  TCP    10.10.11.20:64499      216.239.38.21:443      ESTABLISHED
  TCP    10.10.11.20:64512      142.250.219.206:443    ESTABLISHED
  TCP    10.10.11.20:64514      142.251.150.4:443      ESTABLISHED
  TCP    10.10.11.20:64524      172.217.29.238:443     ESTABLISHED
  TCP    10.10.11.20:64582      108.138.14.18:443      ESTABLISHED
  TCP    10.10.11.20:64616      129.213.104.6:443      ESTABLISHED
  TCP    10.10.11.20:64681      142.250.79.202:443     TIME_WAIT
  TCP    10.10.11.20:64687      3.145.229.23:443       ESTABLISHED
  TCP    10.10.11.20:64791      64.233.186.94:443      ESTABLISHED
  TCP    10.10.11.20:64804      172.66.1.242:443       TIME_WAIT
  TCP    10.10.11.20:64810      172.217.162.170:443    TIME_WAIT
  TCP    10.10.11.20:64849      32.195.17.65:443       ESTABLISHED
  TCP    10.10.11.20:64855      104.16.102.112:443     TIME_WAIT
  TCP    10.10.11.20:64874      172.217.30.227:443     ESTABLISHED
  TCP    10.10.11.20:64976      20.190.173.68:443      TIME_WAIT
  TCP    10.10.11.20:64977      35.241.9.51:443        ESTABLISHED
  TCP    10.10.11.20:65066      142.250.0.95:443       ESTABLISHED
  TCP    10.10.11.20:65098      34.160.81.0:443        ESTABLISHED
  TCP    10.10.11.20:65138      104.26.14.229:443      TIME_WAIT
  TCP    10.10.11.20:65140      142.251.129.67:443     ESTABLISHED
  TCP    10.10.11.20:65162      57.129.18.121:443      ESTABLISHED
  TCP    10.10.11.20:65197      172.66.0.227:443       ESTABLISHED
  TCP    10.10.11.20:65295      142.251.133.195:443    TIME_WAIT
  TCP    10.10.11.20:65306      216.239.34.157:443     TIME_WAIT
  TCP    10.10.11.20:65431      167.235.35.92:443      ESTABLISHED
```

### Codigo Usado:
```
netstat -an | findstr LISTENING
```
### Resultado
```
  TCP    0.0.0.0:135            0.0.0.0:0              LISTENING
  TCP    0.0.0.0:445            0.0.0.0:0              LISTENING
  TCP    0.0.0.0:5040           0.0.0.0:0              LISTENING
  TCP    0.0.0.0:7680           0.0.0.0:0              LISTENING
  TCP    0.0.0.0:27036          0.0.0.0:0              LISTENING
  TCP    0.0.0.0:49664          0.0.0.0:0              LISTENING
  TCP    0.0.0.0:49665          0.0.0.0:0              LISTENING
  TCP    0.0.0.0:49666          0.0.0.0:0              LISTENING
  TCP    0.0.0.0:49667          0.0.0.0:0              LISTENING
  TCP    0.0.0.0:49668          0.0.0.0:0              LISTENING
  TCP    0.0.0.0:49670          0.0.0.0:0              LISTENING
  TCP    10.10.11.20:139        0.0.0.0:0              LISTENING
  TCP    127.0.0.1:51449        0.0.0.0:0              LISTENING
  TCP    127.0.0.1:51451        0.0.0.0:0              LISTENING
  TCP    [::]:135               [::]:0                 LISTENING
  TCP    [::]:445               [::]:0                 LISTENING
  TCP    [::]:7680              [::]:0                 LISTENING
  TCP    [::]:49664             [::]:0                 LISTENING
  TCP    [::]:49665             [::]:0                 LISTENING
  TCP    [::]:49666             [::]:0                 LISTENING
  TCP    [::]:49667             [::]:0                 LISTENING
  TCP    [::]:49668             [::]:0                 LISTENING
  TCP    [::]:49670             [::]:0                 LISTENING
  TCP    [::1]:49669            [::]:0                 LISTENING
```

### Codigo Usado:
```
http://127.0.0.1:5555/
```
### Resultado:

<div align="center">
  <img src="Captura de tela 2026-10-16 092401.png" alt="Tela do 127.0.0.1:5555">
</div>

### Codigo Usado:
```
netstat -an | findstr UDP
```

### Resultado:
```
  UDP    0.0.0.0:123            *:*
  UDP    0.0.0.0:5050           *:*
  UDP    0.0.0.0:5353           *:*
  UDP    0.0.0.0:5353           *:*
  UDP    0.0.0.0:5353           *:*
  UDP    0.0.0.0:5353           *:*
  UDP    0.0.0.0:5353           *:*
  UDP    0.0.0.0:5353           *:*
  UDP    0.0.0.0:5353           *:*
  UDP    0.0.0.0:5355           *:*
  UDP    0.0.0.0:27036          *:*
  UDP    0.0.0.0:54143          *:*
  UDP    0.0.0.0:62630          *:*
  UDP    10.10.11.20:137        *:*
  UDP    10.10.11.20:138        *:*
  UDP    10.10.11.20:1900       *:*
  UDP    10.10.11.20:27036      *:*
  UDP    10.10.11.20:56610      *:*
  UDP    127.0.0.1:1900         *:*
  UDP    127.0.0.1:49664        127.0.0.1:49664
  UDP    127.0.0.1:56611        *:*
  UDP    [::]:123               *:*
  UDP    [::]:5353              *:*
  UDP    [::]:5353              *:*
  UDP    [::]:5353              *:*
  UDP    [::]:5353              *:*
  UDP    [::]:5355              *:*
  UDP    [::]:27036             *:*
  UDP    [::]:54143             *:*
  UDP    [::]:62630             *:*
  UDP    [::1]:1900             *:*
  UDP    [::1]:56609            *:*
  UDP    [fe80::9eab:3841:7073:16c3%7]:1900  *:*
  UDP    [fe80::9eab:3841:7073:16c3%7]:56608  *:*
```

