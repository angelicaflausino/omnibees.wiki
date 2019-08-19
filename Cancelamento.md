# Políticas de Cancelamento
**Políticas de cancelamento são enviadas como objeto parametrizado**.
Será enviado apenas um cancelamento por RatePlan na resposta do objeto **HotelAvail**.
Cenários de respostas:
* Quando o cancelamento é definido para a taxa, a resposta contém o número de dias antes da data de chegada. A regra aplica as informações de custo de cancelamento.
* O número de dias que o custo de cancelamento se aplica é enviado no objeto **Deadline**
* Quando o objeto dealline retornar a informação do dia antes da data de chegada, as políticas de cancelamento são
aplicadas. Fora deste dia, o cancelamento tem 0% do custo.

Os custos de cancelamento podem ser definidos:
1. Porcentagem `AmountPercent.Percent `
2. Valor `AmountPercent.Amount`
3. Número de Noites `AmountPercent.NmbrOfNights`
4. Não Reembolsável, o cancelamento tem o custo 100% do total da reserva `NonRefundable = true`

![Diagrama de Classes](https://github.com/angelicaflausino/omnibees/blob/master/2.png)

## Exemplos XML
### Custo total da reserva
`<CancelPenalties>
 <CancelPenalty>
 <NonRefundable>true</NonRefundable>
 <PenaltyDescription>
 <Description>Rate non refundable</Description>
 <Language xsi:nil="true" />
 <Name>Cancelation policy</Name>
 </PenaltyDescription>
 </CancelPenalty>
</CancelPenalties>`

### Número de Noites
> Este exemplo é para uma política de cancelamento que se aplica no período de 2014-04-23 a 2014-
04-30, em um dia antes da chegada. Quando esta condição se aplica, o custo para o cancelamento será de 3
noites.

`<CancelPenalties>
 <CancelPenalty>
 <ExtensionData />
 <AmountPercent>
 <ExtensionData />
 <Amount>0</Amount>
 <CurrencyCode>EUR</CurrencyCode>
 <NmbrOfNights>3</NmbrOfNights>
 <Percent>0</Percent>
 </AmountPercent>
 <DeadLine>
 <ExtensionData />
 <AbsoluteDeadline xsi:nil="true" />
 <OffsetDropTime>BeforeArrival</OffsetDropTime>
 <OffsetUnitMultiplier>1</OffsetUnitMultiplier>
 <TimeUnitType>Day</TimeUnitType>
 </DeadLine>
 <End>2014-04-30T00:00:00</End>
 <NonRefundable>false</NonRefundable>
 <PenaltyDescription>
 <ExtensionData />
 <Description>Allowed cancelation within 1 days before arrival with 3 nights of
total cost</Description>
 <Language xsi:nil="true" />
 <Name>Cancelation policy</Name>
 </PenaltyDescription>
 <Start>2014-04-23T00:00:00</Start>
 </CancelPenalty>
</CancelPenalties>`

### Valor
> Este exemplo é para a política de cancelamento válida para todos os períodos e indica que o cancelamento
um custo de 25 euros.

`<CancelPenalties>
 <CancelPenalty>
 <AmountPercent>
 <Amount>25.00</Amount>
 <CurrencyCode>EUR</CurrencyCode>
 <NmbrOfNights>0</NmbrOfNights>
 <Percent>0</Percent>
 </AmountPercent>
 <DeadLine>
 <OffsetDropTime>BeforeArrival</OffsetDropTime>
 <OffsetUnitMultiplier>5</OffsetUnitMultiplier>
 <TimeUnitType>Day</TimeUnitType>
 </DeadLine>
 <NonRefundable>false</NonRefundable>
 <PenaltyDescription>
 <Description>Allowed cancelation within 5 days before arrival with 25
Euro</Description>
 <Language xsi:nil="true" />
 <Name>Cancelation policy</Name>
 </PenaltyDescription>
 </CancelPenalty>
</CancelPenalties>`

### Porcentagem
> Este exemplo é para a política de cancelamento válida para todos os períodos e indica que o cancelamento
um custo de 25% do custo total.

`<CancelPenalties>
 <CancelPenalty>
 <AmountPercent>
 <Amount>0</Amount>
 <CurrencyCode>EUR</CurrencyCode>
 <NmbrOfNights>0</NmbrOfNights>
 <Percent>25.00</Percent>
 </AmountPercent>
 <DeadLine>
 <AbsoluteDeadline xsi:nil="true" />
 <OffsetDropTime>BeforeArrival</OffsetDropTime>
 <OffsetUnitMultiplier>5</OffsetUnitMultiplier>
 <TimeUnitType>Day</TimeUnitType>
 </DeadLine>
 <End>2014-04-30T00:00:00</End>
 <NonRefundable>false</NonRefundable>
 <PenaltyDescription>
 <Description>Allowed cancelation within 5 days before arrival with 25% of
total cost</Description>
 <Language xsi:nil="true" />
 <Name>Cancelation policy</Name>
 </PenaltyDescription>
 <Start>2014-04-23T00:00:00</Start>
 </CancelPenalty>
</CancelPenalties>`


