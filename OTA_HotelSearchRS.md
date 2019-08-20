# OTA_HotelSearchRS - Resultado da Pesquisa

***
### Regras Gerais

1. **Echotoken** : Guid exclusivo enviado em cada request.
2. **Quando utilizar a Paginação**:
   * **PageNumber**: Indica a página atual requisitada
   * **MaxResponses**: Indica o tamanho da página
3. **PrimaryLangID**: Indica a linguagem do response
4. **TimeStamp**: Deve sempre ser enviado a data e hora atual padrão UTC
5. **Version**: Versão do serviço
6. **PropertiesType**:
   * MoreIndicator - Indica se há mais itens disponíveis
7. **Property**:
   * CurrencyCode - Especifica a unidade monetária
   * HotelRef:
     - **BrandName**: A marca do hotel (e.g., Courtyard, Hampton Inn).
     - **HotelName**: Nome da propriedade
     - **HotelCode**: Código do Hotel
     - **ChainCode**: Código da Rede de hotéis
   * Award:
     - **Rating**: A avaliação atual do hotel
   * AddressType:
     - **AddressLine**: Endereço do hotél
     - **CityCode**: Código da Cidade
     - **CityName**: Nome da Cidade
     - **CountryCode**: Código do País
     - **CountryName**: Nome do País
     - **PostalCode**: Código Postal
     - **StateProv**: Código do Estado
     - **StateProvCode**: Nome do Estado ou Província
   * Policy:
     - **CheckInTime**: Horário requerido para o check-in
     - **CheckOutTime**: Horário requerido para o check-out
   * PositionType: 
     - **Latitude**: Posição de latitude
     - **Longitude**: Posição de longitude
   * TelephoneInfo:
     - **ShareSyncInd**: Permissão de compartilhamento de dados para a sincronização de informação detida por outras prestadoras de serviços de viagem.
     - **ShareMarketInd**: Permissão de compartilhamento de dados para fins de marketing
     - **PhoneNumber**: Número do telefone
     - **PhoneTechType**: Indica a tecnologia associada ao número de telefone.
     - **PhoneLocationType**: Descreve a localização do telefone.
   * VendorMessage:
     - **Description**: Descrição em formato de texto simples.
   * RateRange:
     - **MinRate**: Número decimal com mínimo de taxa encontrada
     - **CurrencyCode**: Representação da unidade monetária
   * Success: Utilizado para especificar se a comunicação com o serviço for obtida sem erros. Poderá retornar avisos.
   * Warnings: Utilizado para indicar que o request não atendeu as regras de negócio.
   * Errors: Utilizado para indicar erros internos.