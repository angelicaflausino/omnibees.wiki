# Políticas de Pagamento
## OTA_HotelAvailRS
Na versão anterior a 1.8 os tipos de pagamentos autorizados é enviado no objeto **GuaranteesAcceptedType** que faz parte do objeto **RatePlanType**

![Diagrama de Classes](https://github.com/angelicaflausino/omnibees/blob/master/8.png)

Na versão 1.8 as políticas de pagamento são enviadas em **PaymentPolicies** objeto que faz parte do **RatePlan**.

![Diagrama de Classes](https://github.com/angelicaflausino/omnibees/blob/master/9.png)

### Exemplo XML
`<PaymentPolicies>
 <AcceptedPayments>
 <AcceptedPayment>
 <GuaranteeTypeCode>Voucher</GuaranteeTypeCode>
 </AcceptedPayment>
 <AcceptedPayment>
 <GuaranteeTypeCode>CreditCard</GuaranteeTypeCode>
 </AcceptedPayment>
 </AcceptedPayments>
 </PaymentPolicies> `

# OTA_HotelResRQ

Após a pesquisa, o parceiro deve enviar um tipo de pagamento (a partir da resposta enviada por OTA_HotelAvailRS) para o RatePlan que será utilizado no pedido da reserva.
> Observação: o único pagamento permitido para reserva é o pagamento retornado na pesquisa. Para
reservas com mais de um quarto com diferentes planos tarifários, o pagamento que será utilizado
a reserva deve ser permitida em todos os planos tarifários. Por favor, certifique-se de que o tipo de pagamento usado para
a reserva é permitida em todos os planos de tarifas.

O objeto usado para enviar o tipo de pagamento na reserva é: **HotelReservation.ResGlobalInfo.Guarantee.GuaranteesAcceptedType.GuaranteesAccepted.GuaranteeAccepted**

### Exemplo XML
`<HotelReservation>
 <ResGlobalInfo>
 <Guarantee>
 <GuaranteesAcceptedType>
 <GuaranteesAccepted>
 <GuaranteeAccepted>
 <GuaranteeTypeCode>CreditCard</GuaranteeTypeCode>
 <PaymentCard>
 <CardCode>Visa</CardCode>
 <CardHolderName>Consumer</CardHolderName>
 <CardNumber>4111111111111111</CardNumber>
 <EffectiveDate>2014-01-01T00:00:00</EffectiveDate>
 <ExpireDate>2016-06-01T00:00:00</ExpireDate>
 <SeriesCode>737</SeriesCode>
 </PaymentCard>
 <RPH>0</RPH>
 </GuaranteeAccepted>
 </GuaranteesAccepted>
 </GuaranteesAcceptedType>
 </Guarantee>`