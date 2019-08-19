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