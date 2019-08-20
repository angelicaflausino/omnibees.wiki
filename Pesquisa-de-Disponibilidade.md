# OTA_HotelAvailRQ

***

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
6. **IsModify**: Quando `true` fará uma pesquisa com base na reserva de saída
7. **BestOnly**: Quando `true` retornará os hotéis com a melhores taxas
8. **AvailRatesOnly**: Quando `true`, a resposta incluirá apenas as taxas disponíveis para venda. Quando `false`, a resposta incluirá todas as taxas, incluindo as taxas que não estão disponíveis para venda. O valor padrão é  `false`.
9. **OnRequestInd**: Quando `true`, a resposta incluirá as tarifas OnRequest, que podem ser reservadas sem alocação, mas o hotel deve aprovar antes de reservar.
10. **RequestedCurrency**: Usado para retornar somente taxas que estão na moeda solicitada.
11. **POS**:
    - Source: Indica a agência PCC. O método GetAgencies pode ser usado para obter todos os códigos de agências.
    - RequestorId: Somente utilizado se a solicitação for de uma agência ou empresa.
      - Type: Padrão CorporationRepresentative
      - ID: Código da Agência
12. **HotelRef**:
    - HotelCode: Somente enviar se desejar somente as taxas do hotel específico
    - ChainCode: Utilizado para pesquisar somente hotéis da rede. O código é fornecido pelo serviço omnibees.
13. **AddressType**:
    - CountryCode: Código do país
    - StatesProvCode: Código do Estado obtido pelo método GetStateList passando o código do país
    - CityCode: Código da cidade obtido pelo método GetCities passando o CountryCode e o StateSearchCode
    - ZoneCode: Código da Zona que pode ser obtido pelo método GetZonesList passando o ContryUid, StateSearchCode, ZoneSearchCode, CitiesDataUid.
14. **StaydateRange**:
    - Start: Data de Check-in
    - End: Data de Check-out
15. **RoomStayCandidate**:
    - RPH: Esta tag deve ser enviada como um identificador inteiro exclusivo por quarto. Cada RoomstayCandidate deve ter um RPH exclusivo. Este RPH será devolvido em resposta como RoomStayCandidateRPH para identificar o preço do quarto.
    - Quantity: Indica a quantidade de quartos 
    - GuestCount: Usado para especificar a contagem de hóspedes por idade
      - Age: Indica a idade do hóspede. Opcional caso adultos, obrigatório se for criança.
      - Count: Quantidade de hóspedes com a mesma idade
      - Type: Adult, Child ou Infant

