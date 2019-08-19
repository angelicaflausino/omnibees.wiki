# Políticas de Ofertas
O preço total inclui qualquer oferta que a taxa pode ter.
As informações detalhadas sobre as ofertas estão no objeto **Offers**. Uma oferta pode estar disponível para apenas um período de tempo. Se este período não é definido, portanto a oferta é sempre disponível se for associado na tarifa. As ofertas podem se cumulativas ou não cumulativas.
1. Cumulativas - Preço Total = ((Total - Oferta 1) - Oferta 2) - Oferta 3
2. Não Cumulativas - Uma única oferta poderá ser aplicada a taxa

## Tipos de Ofertas:
* Early Booking - aplica um desconto se a reserva for feita até n dias antes do número de dias da data de checkin
* Last Minute Booking - desconto caso a reserva seja feita até o número de dias antes da data de checkin
* Free Nights - esta oferta será aplicada quando o número de reserva da noite for o mesmo
definido na regra de oferta. Esta oferta pode dar noites gratuitas no início da estadia ou
"ate" o fim da estadia dependendo do padrão de desconto.
* Discount - porcentagem de desconto 
* Stay Discount - desconto aplicado em um percentual com base no mínimo de noites e /ou um número máximo de noites.

![Diagrama de classes](https://github.com/angelicaflausino/omnibees/blob/master/5.png)

## Exemplos XML
## Ofertas Cumulativas
`<Offers>
 <Offer>
 <CompatibleOffer>
 <CompatibleOffer>
 <IncompatibleOfferIndicator>false</IncompatibleOfferIndicator>
 <OfferRPH>
 <string>972#0</string>
 </OfferRPH>
 </CompatibleOffer>
 </CompatibleOffer>
 <Description>
 <Description>EarlyBooking 2</Description>
 </Description>
 <Discount>
 <ChargeUnitCode>PerRoomPerStay</ChargeUnitCode>
 <Percent>25</Percent>
 </Discount>
 <OfferCode>971#0</OfferCode>
 <OfferRules>
 <OfferRule>
 <MinAdvancedBookingOffset>50</MinAdvancedBookingOffset>
 </OfferRule>
 </OfferRules>
 <RPH>971#0</RPH>
 </Offer>
 <Offer>
 <ExtensionData />
 <CompatibleOffer>
 <CompatibleOffer>
 <IncompatibleOfferIndicator>false</IncompatibleOfferIndicator>
 <OfferRPH>
 <string>971#0</string>
 </OfferRPH>
 </CompatibleOffer>
 </CompatibleOffer>
 <Description>
 <Description>Early booking 3</Description>
 </Description>
 <Discount>
 <ChargeUnitCode>PerRoomPerStay</ChargeUnitCode>
 <Percent>60</Percent>
 </Discount>
 <OfferCode>972#0</OfferCode>
 <OfferRules>
 <OfferRule>
 <MinAdvancedBookingOffset>90</MinAdvancedBookingOffset>
 </OfferRule>
 </OfferRules>
 <RPH>972#0</RPH>
 </Offer>
</Offers>`

### Não Cumulativa
`<Offers>
 <Offer>
 <Description>
 <Description>Early booking</Description>
 </Description>
 <Discount>
 <ChargeUnitCode>PerRoomPerStay</ChargeUnitCode>
 <Percent>10</Percent>
 </Discount>
 <OfferCode>973#0</OfferCode>
 <OfferRules>
 <OfferRule>
 <DateRestriction>
 <DateRestriction>
 <ExtensionData />
 <End>2014-10-31T00:00:00</End>
 <Start>2014-10-01T00:00:00</Start>
 </DateRestriction>
 </DateRestriction>
 <MinAdvancedBookingOffset>2</MinAdvancedBookingOffset>
 </OfferRule>
 </OfferRules>
 <RPH>973#0</RPH>
 </Offer>
</Offers>`

### Early Booking
`<Offers>
 <Offer>
 <Description>
 <Description>Early booking</Description>
 </Description>
 <Discount>
 <ChargeUnitCode>PerRoomPerStay</ChargeUnitCode>
 <Percent>10</Percent>
 </Discount>
 <OfferCode>975#0</OfferCode>
 <OfferRules>
 <OfferRule>
 <MinAdvancedBookingOffset>2</MinAdvancedBookingOffset>
 </OfferRule>
 </OfferRules>
 <RPH>973#0</RPH>
 </Offer>
</Offers>`

### Last Minute
`<Offers>
 <Offer>
 <Description>
 <Description>Last Minute</Description>
 </Description>
 <Discount>
 <ChargeUnitCode>PerRoomPerStay</ChargeUnitCode>
 <Percent>10</Percent>
 </Discount>
 <OfferCode>974#0</OfferCode>
 <OfferRules>
 <OfferRule>
 <MaxAdvancedBookingOffset>5</MaxAdvancedBookingOffset>
 </OfferRule>
 </OfferRules>
 <RPH>974#0</RPH>
 </Offer>
</Offers>`

### Free nights 
`<Offers>
 <Offer>
 <Description>
 <Description>Free nights</Description>
 </Description>
 <Discount>
 <ChargeUnitCode>PerRoomPerStay</ChargeUnitCode>
 <DiscountPattern>00111</DiscountPattern>
 <NightsDiscounted>3</NightsDiscounted>
 <NightsRequired>5</NightsRequired>
 </Discount>
 <OfferCode>975#0</OfferCode>
 <RPH>975#0</RPH>
 </Offer>
</Offers>`

### Discount
`<Offers>
 <Offer>
 <Description>
 <Description>Discount</Description>
 <Language>en</Language>
 </Description>
 <Discount>
 <ChargeUnitCode>PerRoomPerStay</ChargeUnitCode>
 <Percent>10</Percent>
 </Discount>
 <OfferCode>11287#0</OfferCode>
 <OfferRules>
 <OfferRule>
 <DateRestriction>
 <DateRestriction>
 <End>2015-09-19T00:00:00</End>
 <Start>2015-09-13T00:00:00</Start>
 </DateRestriction>
 </DateRestriction>
 </OfferRule>
 </OfferRules>
 <RPH>11287#0</RPH>
 </Offer>
</Offers>`

### Stay Discount - Requer o mínimo de noites por estadia
`<Offers>
 <Offer>
 <Description>
 <Description>Stay discount min nights</Description>
 <Language>en</Language>
 </Description>
 <Discount>
 <ChargeUnitCode>PerRoomPerStay</ChargeUnitCode>
 <Percent>25</Percent>
 </Discount>
 <OfferCode>11288#0</OfferCode>
 <OfferRules>
 <OfferRule>
 <LengthsOfStay>
 <ArrivalDateBased>true</ArrivalDateBased>
 <LengthsOfStay>
 <LengthOfStay>
 <MinMaxMessageType>SetMinLOS</MinMaxMessageType>
 <Time>5</Time>
 <TimeUnit>Day</TimeUnit>
 </LengthOfStay>
 </LengthsOfStay>
 </LengthsOfStay>
 </OfferRule>
 </OfferRules>
 <RPH>11288#0</RPH>
 </Offer>
</Offers>`

### Stay Discount - Mínimo exigido de noites e não mais do que o máximo de noites para obter
desconto
`<Offers>
 <Offer>
 <Description>
 <Description>Stay discount min/max nights</Description>
 <Language>en</Language>
 </Description>
 <Discount>
 <ChargeUnitCode>PerRoomPerStay</ChargeUnitCode>
 <Percent>30</Percent>
 </Discount>
 <OfferCode>11289#0</OfferCode>
 <OfferRules>
 <OfferRule>
 <LengthsOfStay>
 <ArrivalDateBased>true</ArrivalDateBased>
 <LengthsOfStay>
 <LengthOfStay>
 <MinMaxMessageType>SetMinLOS</MinMaxMessageType>
 <Time>3</Time>
 <TimeUnit>Day</TimeUnit>
 </LengthOfStay>
 <LengthOfStay>
 <MinMaxMessageType>SetMaxLOS</MinMaxMessageType>
 <Time>7</Time>
 <TimeUnit>Day</TimeUnit>
 </LengthOfStay>
 </LengthsOfStay>
 </LengthsOfStay>
 </OfferRule>
 </OfferRules>
 <RPH>11289#0</RPH>
 </Offer>
</Offers>`
