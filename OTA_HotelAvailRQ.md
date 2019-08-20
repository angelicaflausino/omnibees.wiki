# OTA_HotelAvailRQ - Pesquisa de Disponibilidade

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
    - BookingCode: Usado para passar o número da reserva em caso de alteração de rerserva.
16. **Position**: Usado para especificar a posição da área desejada. Deve ser enviado no formato decimal. Melhor usado quando o raio é passado também.
17. **RadiusType**: Usado para pesquisar em uma área de raio. O ponto de cálculo será a posição passada no objeto Position ou o cityCode transmitido em addresstype.
18. **Location**: Utilizado para pesquisar hotéis por um código IATA
19. **Award**:
    - Rating: Usado para pesquisar as partidas mínimas dos hotéis desejados.
20. **GetPricesPerGuest**:
    - `true` ou `false`, indicando se a resposta deve incluir os preços para adultos e crianças nos campos Total, TPA_Extension no objeto RoomRate.
21. **RatePlanCandidate**:
    - GroupCode: Usado para desbloquear taxas exclusivas para um código de grupo específico
    - PromotionCode: Usado para obter um desconto para taxas permitidas para ter um desconto para o código informado
22. **ProfileInfo**: 
    * UniqueID
    - ID: Id da empresa ou número da reserva. O número da reserva é obrigatório nos casos de alteração da reserva.
    - Type: **Companhy** (Não Company ref. doc.) para empresa ou **Reservation** se o ID for o número da reserva
23. **TPA_Extensions**:
    - AmountIncludingMarkup: Quando `true` indica que a resposta deve incluir taxas com valor incluindo markup (taxas comissionáveis), `false` caso contrário. O padrão é `true`
    - AmountNotIncludingMarkup: Quando `true`, indica que a resposta deve incluir taxas com valor que não inclui marcação (Taxas líquidas), caso contrário, é `false`. O padrão é `true`.
    - AmountIsPackageRates: Quando `true` indica que a resposta deve incluir taxas que são pacote. Atualmente, as taxas de pacotes estão no modelo de rede, caso contrário, é falso. O padrão é `true`.
    - MultimediaObjects: Usado para pedir várias imagens em resposta.

## Exemplos XML

### Com Paginação
`<OTA_HotelAvailRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">   <BestOnly>true</BestOnly>   <EchoToken>eacffe1d-e505-4b5e-b7f5-04b965525427</EchoToken>   <HotelSearchCriteria>     <Criterion>       <RoomStayCandidatesType>         <RoomStayCandidates>           <RoomStayCandidate>             <GuestCountsType>               <GuestCounts>                 <GuestCount>                   <AgeQualifyCode>Adult</AgeQualifyCode>                   <Count>1</Count>                 </GuestCount>               </GuestCounts>             </GuestCountsType>             <Quantity>1</Quantity>           </RoomStayCandidate>         </RoomStayCandidates>       </RoomStayCandidatesType>       <StayDateRange>         <End>2014-04-02T00:00:00</End>         <Start>2014-03-27T00:00:00</Start>       </StayDateRange>     </Criterion>   </HotelSearchCriteria>   <MaxResponses>50</MaxResponses>   <PageNumber>1</PageNumber>   <PrimaryLangID>en</PrimaryLangID>   <Target>Test</Target>   <TimeStamp>2014-03-26T11:12:09.9023809+00:00</TimeStamp>   <Version>1</Version> </OTA_HotelAvailRQ> `

### Sem paginação

`<OTA_HotelAvailRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">   <BestOnly>false</BestOnly>   <EchoToken>e4fdb263-d8d5-45fc-8352-e14eabae191a</EchoToken>   <HotelSearchCriteria>     <Criterion>       <RoomStayCandidatesType>         <RoomStayCandidates>           <RoomStayCandidate>             <GuestCountsType>               <GuestCounts>                 <GuestCount>                   <AgeQualifyCode>Adult</AgeQualifyCode>                   <Count>1</Count>                 </GuestCount>               </GuestCounts>             </GuestCountsType>             <Quantity>1</Quantity>           </RoomStayCandidate>         </RoomStayCandidates>       </RoomStayCandidatesType>       <StayDateRange>         <End>2014-04-02T00:00:00</End>         <Start>2014-03-27T00:00:00</Start>       </StayDateRange>     </Criterion>   </HotelSearchCriteria>   <MaxResponses xsi:nil="true" />   <PageNumber xsi:nil="true" />   <PrimaryLangID>en</PrimaryLangID>   <Target>Test</Target>   <TimeStamp>2014-03-26T11:15:23.8454004+00:00</TimeStamp>   <Version>1</Version> </OTA_HotelAvailRQ>` 

### Utilizando BestOnly (melhores taxas por hotel)

`<OTA_HotelAvailRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">   <BestOnly>true</BestOnly>   <EchoToken>0684642f-aaeb-4aad-ae59-9e80c4242639</EchoToken>   <HotelSearchCriteria>     <Criterion>       <RoomStayCandidatesType>         <RoomStayCandidates>           <RoomStayCandidate>             <GuestCountsType>               <GuestCounts>                 <GuestCount>                   <Age xsi:nil="true" />                   <AgeQualifyCode>Adult</AgeQualifyCode>                   <Count>1</Count>                 </GuestCount>               </GuestCounts>             </GuestCountsType>             <Quantity>1</Quantity>             <RoomID xsi:nil="true" />           </RoomStayCandidate>         </RoomStayCandidates>       </RoomStayCandidatesType>       <StayDateRange>         <End>2014-04-02T00:00:00</End>         <Start>2014-03-27T00:00:00</Start>       </StayDateRange>     </Criterion>   </HotelSearchCriteria>   <MaxResponses>50</MaxResponses>   <PageNumber>1</PageNumber>   <PrimaryLangID>en</PrimaryLangID>   <Target>Test</Target>   <TimeStamp>2014-03-26T11:18:24.1082087+00:00</TimeStamp>   <Version>1</Version> </OTA_HotelAvailRQ> `

### Quartos com diferentes ocupações

`<OTA_HotelAvailRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">   <BestOnly>true</BestOnly>   <EchoToken>2cb20b01-c69e-4f0d-8c66-d5d8cee173cc</EchoToken>   <HotelSearchCriteria>     <Criterion>       <RoomStayCandidatesType>         <RoomStayCandidates>           <RoomStayCandidate>             <GuestCountsType>               <GuestCounts>                 <GuestCount>                   <Age xsi:nil="true" />                   <AgeQualifyCode>Adult</AgeQualifyCode>                   <Count>1</Count>                 </GuestCount>                 <GuestCount>                   <Age>4</Age>                   <AgeQualifyCode>Child</AgeQualifyCode>                   <Count>1</Count>                 </GuestCount>               </GuestCounts>             </GuestCountsType>             <Quantity>1</Quantity>             <RPH>0</RPH>             <RoomID xsi:nil="true" />           </RoomStayCandidate>           <RoomStayCandidate>             <GuestCountsType>               <GuestCounts>                 <GuestCount>                   <Age xsi:nil="true" />                   <AgeQualifyCode>Adult</AgeQualifyCode>                   <Count>3</Count>                 </GuestCount>               </GuestCounts>             </GuestCountsType>             <Quantity>1</Quantity>             <RPH>1</RPH>             <RoomID xsi:nil="true" />           </RoomStayCandidate>         </RoomStayCandidates>       </RoomStayCandidatesType>       <StayDateRange>         <End>2014-05-27T00:00:00</End>         <Start>2014-05-21T00:00:00</Start>       </StayDateRange>     </Criterion>   </HotelSearchCriteria>   <MaxResponses>50</MaxResponses>   <PageNumber>1</PageNumber>   <PrimaryLangID>en</PrimaryLangID>   <Target>Test</Target>   <TimeStamp>2014-05-20T15:41:35.6735222+01:00</TimeStamp><Version>1</Version> </OTA_HotelAvailRQ>`

> OBSERVE: O RPH será usado para fazer uma relação entre solicitação e resposta. Por exemplo, na resposta RoomStayCandidateRPH indica o rph usado para pesquisar uma ocupação específica.
> Para a reserva, o parceiro precisa dividir o objeto de taxas de quarto e enviá-lo como estada do quarto.

`<RoomRates>           <RoomRate>             <EffectiveDate>2014-05-21T00:00:00</EffectiveDate>             <ExpireDate>2014-05-27T00:00:00</ExpireDate>             <RoomStayCandidateRPH>0</RoomStayCandidateRPH> `

### Pesquisando por código IATA com 2 Adultos e sem crianças

`<?xml version="1.0" encoding="utf-8"?> <OTA_HotelAvailRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">   <EchoToken>a34bdc80-ce89-4083-bf19-8c4f8cf87302</EchoToken>   <HotelSearchCriteria>     <Criterion>       <Location>         <CodeContext>IATA</CodeContext>         <LocationCode>FAO</LocationCode>       </Location>       <RoomStayCandidatesType>         <RoomStayCandidates>           <RoomStayCandidate>             <GuestCountsType>               <GuestCounts>                 <GuestCount>                   <Age xsi:nil="true" />                   <AgeQualifyCode>Adult</AgeQualifyCode>                   <Count>2</Count>                 </GuestCount>               </GuestCounts>             </GuestCountsType>             <RoomID xsi:nil="true" />           </RoomStayCandidate>         </RoomStayCandidates>       </RoomStayCandidatesType>       <StayDateRange>         <End>2013-08-03T00:00:00</End>         <Start>2013-08-01T00:00:00</Start>       </StayDateRange>     </Criterion>   </HotelSearchCriteria>   <MaxResponses>50</MaxResponses>   <PageNumber>1</PageNumber>   <PrimaryLangID>en</PrimaryLangID>   <Target>Test</Target>   <TimeStamp>2013-07-10T14:58:27.5930934+01:00</TimeStamp>   <Version>1</Version> </OTA_HotelAvailRQ> `

### Pesquisando por código IATA com 2 Adultos e 2 crianças

`<?xml version="1.0" encoding="utf-8"?> <OTA_HotelAvailRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">   <EchoToken>3bdc9519-f4e2-4554-bf1b-7f81af1a3f07</EchoToken>   <HotelSearchCriteria>     <Criterion>       <Location>         <CodeContext>IATA</CodeContext>         <LocationCode>FAO</LocationCode>       </Location>       <RoomStayCandidatesType>         <RoomStayCandidates>           <RoomStayCandidate>             <GuestCountsType>               <GuestCounts>                 <GuestCount>                   <Age xsi:nil="true" />                   <AgeQualifyCode>Adult</AgeQualifyCode>                   <Count>2</Count>                 </GuestCount>                 <GuestCount>                   <Age>1</Age>                   <AgeQualifyCode>Child</AgeQualifyCode>                   <Count>1</Count>                 </GuestCount>                 <GuestCount>                   <Age>5</Age>                   <AgeQualifyCode>Child</AgeQualifyCode>                   <Count>1</Count>                 </GuestCount>               </GuestCounts>             </GuestCountsType>             <RoomID xsi:nil="true" />           </RoomStayCandidate>         </RoomStayCandidates>       </RoomStayCandidatesType>       <StayDateRange>         <End>2013-08-18T00:00:00</End>         <Start>2013-08-11T00:00:00</Start>       </StayDateRange>     </Criterion>   </HotelSearchCriteria>   <MaxResponses>50</MaxResponses>   <PageNumber>1</PageNumber>   <PrimaryLangID>en</PrimaryLangID>   <Target>Test</Target>   <TimeStamp>2013-07-10T15:12:07.905835+01:00</TimeStamp>   <Version>1</Version> </OTA_HotelAvailRQ>`

### Pesquisando por País/Estado/Cidade

`<?xml version="1.0" encoding="utf-8"?> <OTA_HotelAvailRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">   <EchoToken>cc119c6a-9c28-4298-96cf-9b7c7017804d</EchoToken>   <HotelSearchCriteria>     <Criterion>       <Address>         <CityCode>3304186</CityCode>         <CountryCode>157</CountryCode>         <StateProvCode>7466773</StateProvCode>       </Address>       <RoomStayCandidatesType>         <RoomStayCandidates>           <RoomStayCandidate>             <GuestCountsType>               <GuestCounts>                 <GuestCount>                   <Age xsi:nil="true" />                   <AgeQualifyCode>Adult</AgeQualifyCode>                   <Count>2</Count>                 </GuestCount>               </GuestCounts>             </GuestCountsType>             <RoomID xsi:nil="true" />           </RoomStayCandidate>         </RoomStayCandidates>       </RoomStayCandidatesType>       <StayDateRange>         <End>2013-08-18T00:00:00</End>         <Start>2013-08-11T00:00:00</Start>       </StayDateRange>     </Criterion>   </HotelSearchCriteria>   <MaxResponses>50</MaxResponses>   <PageNumber>1</PageNumber>   <PrimaryLangID>en</PrimaryLangID>   <Target>Test</Target>   <TimeStamp>2013-07-10T15:13:34.5974162+01:00</TimeStamp>   <Version>1</Version> </OTA_HotelAvailRQ> 
 `

### Pesquisando por Agência PCC

`<?xml version="1.0" encoding="utf-8"?> <OTA_HotelAvailRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">   <EchoToken>82de21b4-9f43-46e8-b370-810301b3758c</EchoToken>   <HotelSearchCriteria>     <Criterion>       <Location>         <CodeContext>IATA</CodeContext>        <LocationCode>FAO</LocationCode>       </Location>       <RoomStayCandidatesType>         <RoomStayCandidates>           <RoomStayCandidate>             <GuestCountsType>               <GuestCounts>                 <GuestCount>                   <Age xsi:nil="true" />                   <AgeQualifyCode>Adult</AgeQualifyCode>                   <Count>2</Count>                 </GuestCount>               </GuestCounts>             </GuestCountsType>             <RoomID xsi:nil="true" />           </RoomStayCandidate>         </RoomStayCandidates>       </RoomStayCandidatesType>       <StayDateRange>         <End>2013-08-03T00:00:00</End>         <Start>2013-08-01T00:00:00</Start>       </StayDateRange>     </Criterion>   </HotelSearchCriteria>   <MaxResponses>50</MaxResponses>   <POS>     <Sources>       <Source>         <PseudoCityCode>2015</PseudoCityCode>       </Source>     </Sources>   </POS>   <PageNumber>1</PageNumber>   <PrimaryLangID>en</PrimaryLangID>   <Target>Test</Target>   <TimeStamp>2013-07-10T15:45:12.5652731+01:00</TimeStamp>   <Version>1</Version> </OTA_HotelAvailRQ> `

### Utilizando o Código da Empresa

`<?xml version="1.0" encoding="utf-8"?> <OTA_HotelAvailRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">   <EchoToken>ba63fa7b-476e-4ee4-a4a1-c1e65e2a4f1a</EchoToken>   <HotelSearchCriteria>     <Criterion>       <Location>         <CodeContext>IATA</CodeContext>         <LocationCode>FAO</LocationCode>       </Location>       <ProfilesType>         <ProfileInfos>           <ProfileInfo>             <UniqueID>               <ID>2151456</ID>               <Type>Company</Type>             </UniqueID>           </ProfileInfo>         </ProfileInfos>       </ProfilesType>       <RoomStayCandidatesType>         <RoomStayCandidates>           <RoomStayCandidate>             <GuestCountsType>               <GuestCounts>                 <GuestCount>                   <Age xsi:nil="true" />                   <AgeQualifyCode>Adult</AgeQualifyCode>                   <Count>2</Count>                 </GuestCount>               </GuestCounts>             </GuestCountsType>             <RoomID xsi:nil="true" />           </RoomStayCandidate>         </RoomStayCandidates>       </RoomStayCandidatesType>       <StayDateRange>         <End>2013-08-03T00:00:00</End>         <Start>2013-08-01T00:00:00</Start>       </StayDateRange>     </Criterion>   </HotelSearchCriteria>   <MaxResponses>50</MaxResponses>   <PageNumber>1</PageNumber>   <PrimaryLangID>en</PrimaryLangID>   <Target>Test</Target>   <TimeStamp>2013-07-10T15:47:10.3071276+01:00</TimeStamp>   <Version>1</Version> </OTA_HotelAvailRQ> 
 `

### Utilizando o código da Agência e da Empresa

`<?xml version="1.0" encoding="utf-8"?> <OTA_HotelAvailRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">   <EchoToken>4d0c94a2-e2b6-4f5d-bfdd-c5c12b7261c1</EchoToken>   <HotelSearchCriteria>     <Criterion>       <ProfilesType>         <ProfileInfos>           <ProfileInfo>             <UniqueID>               <ID>2151456</ID>               <Type>Company</Type>             </UniqueID>           </ProfileInfo>         </ProfileInfos>       </ProfilesType>       <RoomStayCandidatesType>         <RoomStayCandidates>           <RoomStayCandidate>             <GuestCountsType>               <GuestCounts>                 <GuestCount>                   <Age xsi:nil="true" />                   <AgeQualifyCode>Adult</AgeQualifyCode>                   <Count>1</Count>                 </GuestCount>               </GuestCounts>             </GuestCountsType>             <RoomID xsi:nil="true" />           </RoomStayCandidate>         </RoomStayCandidates>       </RoomStayCandidatesType>       <StayDateRange>         <End>2013-08-18T00:00:00</End>         <Start>2013-08-11T00:00:00</Start>       </StayDateRange>     </Criterion>   </HotelSearchCriteria>   <MaxResponses>50</MaxResponses>   <POS>     <Sources>       <Source>         <PseudoCityCode>2015</PseudoCityCode>       </Source>     </Sources>   </POS>   <PageNumber>1</PageNumber>   <PrimaryLangID>en</PrimaryLangID>   <Target>Test</Target>   <TimeStamp>2013-07-10T15:47:54.5316173+01:00</TimeStamp>   <Version>1</Version> </OTA_HotelAvailRQ>`

### Pesquisando por agência ou uma agência de empresa

`<OTA_HotelAvailRQ xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">   <BestOnly>true</BestOnly>   <EchoToken>5caa3514-fd68-4874-a5b8-a907efa99284</EchoToken>   <HotelSearchCriteria>     <Criterion>       <RoomStayCandidatesType>         <RoomStayCandidates>           <RoomStayCandidate>             <GuestCountsType>               <GuestCounts>                 <GuestCount>                   <Age xsi:nil="true" />                   <AgeQualifyCode>Adult</AgeQualifyCode>                   <Count>1</Count>                 </GuestCount>               </GuestCounts>             </GuestCountsType>             <Quantity>1</Quantity>             <RPH>0</RPH>             <RoomID xsi:nil="true" />           </RoomStayCandidate>         </RoomStayCandidates>       </RoomStayCandidatesType>       <StayDateRange>         <End>2014-07-01T00:00:00</End>         <Start>2014-06-25T00:00:00</Start>       </StayDateRange>     </Criterion>   </HotelSearchCriteria>   <MaxResponses>50</MaxResponses>   <POS>     <Sources>       <Source>         <RequestorID>           <ID>TESTP|ABB</ID>           <Type>CorporationRepresentative</Type>         </RequestorID>       </Source>     </Sources>   </POS>   <PageNumber>1</PageNumber>   <PrimaryLangID>en</PrimaryLangID>   <Target>Test</Target>   <TimeStamp>2014-06-24T12:54:42.9948777+01:00</TimeStamp>   <Version>1</Version> </OTA_HotelAvailRQ>`

### Utilizando todos os filtros

`<?xml version="1.0" encoding="utf-8"?> <OTA_HotelAvailRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">   <EchoToken>2350ffd2-4c3f-45c7-a49f-5e1be671568f</EchoToken>  
  <HotelSearchCriteria>     <Criterion>       <Address>         <CityCode>3304186</CityCode>         <CountryCode>157</CountryCode>         <StateProvCode>7466773</StateProvCode>         <ZoneCode>258622544</ZonCode>       </Address>       <Award>         <Rating>4</Rating>       </Award>       <HotelRef>         <HotelRef>           <ChainCode>1232</ChainCode>           <HotelCode>1814</HotelCode>         </HotelRef>       </HotelRef>       <Location>         <CodeContext>IATA</CodeContext>         <LocationCode>FAO</LocationCode>       </Location>       <ProfilesType>         <ProfileInfos>           <ProfileInfo>             <UniqueID>               <ID>12315</ID>               <Type>Company</Type>             </UniqueID>           </ProfileInfo>         </ProfileInfos>       </ProfilesType>       <RateRanges>         <RateRange>           <MaxRate>250</MaxRate>           <MinRate>10</MinRate>         </RateRange>       </RateRanges>       <RoomStayCandidatesType>         <RoomStayCandidates>           <RoomStayCandidate>             <GuestCountsType>               <GuestCounts>                 <GuestCount>                   <Age xsi:nil="true" />                   <AgeQualifyCode>Adult</AgeQualifyCode>                   <Count>2</Count>                 </GuestCount>                 <GuestCount>                   <Age>0</Age>                   <AgeQualifyCode>Child</AgeQualifyCode>                   <Count>1</Count>                 </GuestCount>                 <GuestCount>                   <Age>5</Age>                   <AgeQualifyCode>Child</AgeQualifyCode>                   <Count>1</Count> 
</GuestCount>               </GuestCounts>             </GuestCountsType>             <RoomID>5820</RoomID>           </RoomStayCandidate>         </RoomStayCandidates>       </RoomStayCandidatesType>       <StayDateRange>         <End>2013-08-03T00:00:00</End>         <Start>2013-08-01T00:00:00</Start>       </StayDateRange>     </Criterion>   </HotelSearchCriteria>   <MaxResponses>50</MaxResponses>   <POS>     <Sources>       <Source>         <PseudoCityCode>2015</PseudoCityCode>       </Source>     </Sources>   </POS>   <PageNumber>1</PageNumber>   <PrimaryLangID>en</PrimaryLangID>   <Target>Test</Target>   <TimeStamp>2013-07-10T15:56:52.8265903+01:00</TimeStamp>   <Version>1</Version> </OTA_HotelAvailRQ>`
