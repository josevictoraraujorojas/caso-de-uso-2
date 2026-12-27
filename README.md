# Backend — Caso de Uso 2: Monitoramento Ambiental

**Java 17 · Spring Boot 4.0.5 · MQTT · InfluxDB · Neo4j**

Este repositório integra o backend do segundo caso de uso do TCC sobre IoT integrado a bancos de dados de séries temporais e bancos orientados a grafos no IF Goiano – Campus Urutaí.

## Objetivo

Receber e processar medições ambientais enviadas por um ESP32 com sensores, relacionadas ao ambiente de criação de suínos. O backend integra a comunicação MQTT à persistência e à associação dos registros com os dispositivos e locais monitorados.

## Contexto da arquitetura

O fluxo geral considerado no TCC é:

```text
Sensores ambientais
       |
       v
      ESP32
       |
       v
  MQTT broker
       |
       v
 Aplicação backend
   |           |
   v           v
InfluxDB     Neo4j
```

O **InfluxDB** armazena medições ao longo do tempo. O **Neo4j** representa entidades e relações, como dispositivos, sensores, ambientes e locais. A aplicação faz a integração entre as mensagens recebidas e os dados de contexto disponíveis.

## Sensores e dados

A montagem do segundo caso de uso contempla:

- **DHT22/AM2301:** temperatura e umidade relativa do ar;
- **MQ-135:** leitura analógica relacionada à qualidade do ar, cuja conversão em concentração depende de calibração;
- **LDR:** leitura relativa da luminosidade.

O firmware publica as medições pelo tópico MQTT `ambientedata`, conforme a configuração documentada. O formato exato dos campos deve permanecer compatível com o produtor ESP32 e com o consumidor da aplicação.

## Tecnologias da arquitetura

| Tecnologia | Versão / dependência | Papel |
| --- | --- | --- |
| Java | 17 | Linguagem e ambiente de execução |
| Spring Boot | 4.0.5 | Aplicação back-end e APIs REST |
| Eclipse Paho | 1.2.5 | Cliente MQTT |
| InfluxDB Java Client | 6.6.0 | Acesso ao banco de séries temporais |
| Spring Data Neo4j | Gerenciada pelo Spring Boot | Persistência e consulta de grafos |
| ModelMapper | 3.0.0 | Mapeamento de objetos |
| Springdoc OpenAPI | 3.0.1 | Documentação interativa da API |
| Maven Wrapper | Incluído no repositório | Build e execução |

Versões declaradas em [pom.xml](pom.xml).

## Configuração e execução

**Pré-requisitos:** JDK 17, acesso a um broker MQTT e instâncias autorizadas do InfluxDB e do Neo4j.

As propriedades da aplicação encontram-se em `src/main/resources/application.properties`. Configure os valores para o seu próprio ambiente, preferencialmente em um arquivo de configuração externo que não seja versionado.

| Grupo | Propriedades |
| --- | --- |
| MQTT | `mqtt.broker`, `mqtt.client-id`, `mqtt.topics`, `mqtt.qos` |
| InfluxDB | `influx.url`, `influx.org`, `influx.bucket`, `influx.token` |
| Neo4j | `spring.neo4j.uri`, `spring.neo4j.authentication.username`, `spring.neo4j.authentication.password` |

Não reutilize tokens ou senhas de terceiros e não publique credenciais reais. As configurações sensíveis devem ser definidas localmente em um ambiente autorizado.

O projeto inclui o Maven Wrapper. Após configurar os serviços, execute na raiz:

**Linux/macOS**

```bash
./mvnw spring-boot:run
```

**Windows (PowerShell)**

```powershell
.\mvnw.cmd spring-boot:run
```

Para executar a suíte de testes disponível:

```bash
./mvnw test
```

No Windows, utilize `.\mvnw.cmd test`. Testes que dependem dos serviços externos exigem os respectivos ambientes de teste configurados.

## Relação com o firmware

O firmware de aquisição do caso de uso está em [esp-caso-uso-2](https://github.com/josevictoraraujorojas/esp-caso-uso-2).

## Observações

- A disponibilidade dos dados depende da conexão entre ESP32, broker MQTT e backend.
- A qualidade das medições depende dos sensores, da montagem e da calibração.
- Os detalhes de endpoints, classes, variáveis de ambiente e esquema de persistência devem acompanhar a implementação atual do repositório.

## Documentação da API (Swagger / OpenAPI)

Após iniciar a aplicação, acesse a documentação interativa:

- **Swagger UI:** http://localhost:8080/swagger-ui/index.html
- **Especificação OpenAPI (JSON):** http://localhost:8080/v3/api-docs

Se a aplicação estiver configurada em outra porta, substitua `8080` pela porta utilizada. O Springdoc identifica os endpoints dos controllers e gera os esquemas dos DTOs usados como parâmetros e respostas.

## Projeto relacionado

Este repositório é parte da arquitetura IoT híbrida avaliada no TCC. Consulte também o [outro caso de uso](https://github.com/josevictoraraujorojas/caso-de-uso-1) para conhecer a aplicação da mesma proposta em um cenário diferente.
