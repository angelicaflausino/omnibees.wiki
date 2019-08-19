# Pesquisa de Hotéis
Fornece informações sobre hotéis ativos. Essas informações incluem endereço, contatos, classificação, políticas de check-in e check-out, geolocalização, facilidades do quarto e do hotel.

> É possível solicitar a pesquisa com páginação ou sem paginação. Para paginar basta preencher o número de página e o tamanho que é necessário para a busca. Caso não há a necessidade de páginação a informação poderá ser passada como nula.

## OTA_HotelSearchRQ

***

![Diagrama de Classes](https://github.com/angelicaflausino/omnibees/blob/master/10.png)

### Regras Gerais
**M**: Mandatory (obrigatório)
**O**: Optional (opcional)

1. **Echotoken - (M)** : Guid exclusivo enviado em cada request.
2. **Quando utilizar a Paginação (O)**:
   * **PageNumber - (O)**: Indica a página atual
   * **MaxResponses (O)**: Indica o tamanho da página
3. **PrimaryLangID - (O)**: Configura a linguagem do response
4. **TimeStamp - (M)**: Deve sempre ser enviado a data e hora atual padrão UTC
5. **Version - (M)**: Versão do serviço
6. **Target - (M)**: Alvo do serviço ex: Test
7. **HotelRef**:
   * **HotelCode**: deve ser enviado o código do hotel apenas se for necessário para um hotel específico
   * **ChainCode**: utilizado para específicar o código da rede de hóteis
8. **AddressType**
   * **CountryCode**: O código UID do país, pode ser obtido em GetCitiesList
   * **StatesProvCode**: Pode ser obtido no método GetStateList passando o CountryCode
   * **CityCode**: Pode ser obtido no método GetCities passando o CountryCode e StateSearchCode
   * **ZoneCode**: Pode ser obtido no método GetZonesList pelo ContryUid, StateSearchCode, ZoneSearchCode, CitiesDataUid
9. **Location**: Utilizado na busca de hotéis pelo código IATA

## Exemplos XML

### Com paginação
`<OTA_HotelSearchRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema">
 <Criteria>
 <Criterion />
 </Criteria>
 <EchoToken>aaac089f-4c3f-4a8a-85d6-2192a198574b</EchoToken>
 <MaxResponses>50</MaxResponses>
 <PageNumber>1</PageNumber>
 <PrimaryLangID>en</PrimaryLangID>
 <Target>Test</Target>
 <TimeStamp>2014-03-26T09:58:13.6386147Z</TimeStamp>
 <Version>1</Version>
</OTA_HotelSearchRQ>`

### Sem paginação

`<OTA_HotelSearchRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema">
 <Criteria>
 <Criterion />
 </Criteria>
 <EchoToken>aaac089f-4c3f-4a8a-85d6-2192a198574b</EchoToken>
 <MaxResponses xsi:nil="true" />
 <PageNumber xsi:nil="true" />
 <PrimaryLangID>en</PrimaryLangID>
 <Target>Test</Target>
 <TimeStamp>2014-03-26T09:58:13.6386147Z</TimeStamp>
 <Version>1</Version>
</OTA_HotelSearchRQ>`

### Por UID de cidade

`<OTA_HotelSearchRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema">
 <Criteria>
 <Criterion>
 <Address>
 <CityCode>509072</CityCode>
 <CountryCode>157</CountryCode>
 <StateProvCode>3017993</StateProvCode>
 </Address>
 </Criterion>
 </Criteria>
 <EchoToken>7955c0a0-2672-4690-ba8e-e73e2e64857b</EchoToken>
 <MaxResponses xsi:nil="true" />
 <PageNumber xsi:nil="true" />
 <PrimaryLangID>en</PrimaryLangID>
 <Target>Test</Target>
 <TimeStamp>2014-03-26T11:07:56.1859062Z</TimeStamp>
 <Version>1</Version>
</OTA_HotelSearchRQ>`

### Por código IATA

`<?xml version="1.0" encoding="utf-8"?>
<OTA_HotelSearchRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema">
 <Criteria>
 <Criterion>
 <Location>
 <CodeContext>IATA</CodeContext>
 <LocationCode>FAO</LocationCode>
 </Location>
 </Criterion>
 </Criteria>
 <EchoToken>5bc9fec9-ff9b-4dd0-bb50-926211ce85fd</EchoToken>
 <MaxResponses>50</MaxResponses>
 <PageNumber>1</PageNumber>
 <PrimaryLangID>en</PrimaryLangID>
 <Target>Test</Target>
 <TimeStamp>2013-07-10T13:23:34.5375243Z</TimeStamp>
 <Version>1</Version>
</OTA_HotelSearchRQ> `

### Busca com códigos de País/Estado/Cidade/Zona

`<?xml version="1.0" encoding="utf-8"?>
<OTA_HotelSearchRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema">
 <Criteria>
 <Criterion>
 <Address>
 <CityCode>509072</CityCode>
 <CountryCode>157</CountryCode>
 <StateProvCode>3017993</StateProvCode>
 <ZoneCode>5588584</ZoneCode>
 </Address>
 </Criterion>
 </Criteria>
 <EchoToken>29523f10-eef8-4811-8cd4-85b2eb09c2ca</EchoToken>
 <MaxResponses>50</MaxResponses>
 <PageNumber>1</PageNumber>
 <PrimaryLangID>en</PrimaryLangID>
 <Target>Test</Target>
 <TimeStamp>2013-07-10T13:30:18.6129035Z</TimeStamp>
 <Version>1</Version>
</OTA_HotelSearchRQ>`

### Todos os hotéis da base de dados

`<?xml version="1.0" encoding="utf-8"?>
<OTA_HotelSearchRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema">
 <Criteria>
 <AvailableOnlyIndicator>false</AvailableOnlyIndicator>
 <Criterion>
 </Criterion>
 </Criteria>
 <EchoToken>a5dfe129-f72b-492c-b5fc-70d63b4a7201</EchoToken>
 <MaxResponses>50</MaxResponses>
 <PageNumber>1</PageNumber>
 <PrimaryLangID>en</PrimaryLangID>
 <Target>Test</Target>
 <TimeStamp>2014-10-13T10:38:39.3646409Z</TimeStamp>
 <Version>1.0</Version>
</OTA_HotelSearchRQ>`

### Apenas hotéis disponíveis

`<?xml version="1.0" encoding="utf-8"?>
<OTA_HotelSearchRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema">
 <Criteria>
 <AvailableOnlyIndicator>true</AvailableOnlyIndicator>
 <Criterion>
 </Criterion>
 </Criteria>
 <EchoToken>a5dfe129-f72b-492c-b5fc-70d63b4a7201</EchoToken>
 <MaxResponses>50</MaxResponses>
 <PageNumber>1</PageNumber>
 <PrimaryLangID>en</PrimaryLangID>
 <Target>Test</Target>
 <TimeStamp>2014-10-13T10:38:39.3646409Z</TimeStamp>
 <Version>1.0</Version>
</OTA_HotelSearchRQ>`

