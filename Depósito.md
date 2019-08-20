# Políticas de Depósito

## Para OTA_HotelAvailRS

***
As políticas de depósito estão em **OTA_HotelAvailRS** para permitir saber que tipo de depósito é permitido para reservas.
Só serão aceitos depósitos que são validos para o plano de tarifas solicitado.
> Quando o pedido de reserva contém política de depósito de cartão de crédito, o método de pagamento tem de ser cartão de crédito. O Omnibees irá utilizar o método de pagamento "Cartão de Crédito" para salvar as informações sobre o depósito.

![Diagrama de Classes](https://github.com/angelicaflausino/omnibees/blob/master/1.png)

### Exemplo XML

`<Guarantees>
 <Guarantee>
 <AmountPercent>
 <Amount>0</Amount>
 <CurrencyCode>EUR</CurrencyCode>
 <NmbrOfNights>2</NmbrOfNights>
 <Percent>0</Percent>
 </AmountPercent>
 <DeadLine>
 <OffsetDropTime>BeforeArrival</OffsetDropTime>
 <OffsetUnitMultiplier>0</OffsetUnitMultiplier>
 <TimeUnitType>Day</TimeUnitType>
 </DeadLine>
 <End>2015-06-25T00:00:00</End>
 <GuaranteeCode>2481</GuaranteeCode>
 <GuaranteeDescription>
 <Description>Deposito Custo 5</Description>
 <Language>en</Language>
 <Name>Deposito Custo 5</Name>
 </GuaranteeDescription>
 <GuaranteesAcceptedType>
 <GuaranteesAccepted>
 <GuaranteeAccepted>
 <GuaranteeTypeCode>CreditCard</GuaranteeTypeCode>
 <RPH>0</RPH>
 </GuaranteeAccepted>
 <GuaranteeAccepted>
 <GuaranteeTypeCode>CompanyNameOrAddress</GuaranteeTypeCode>
 <RPH>0</RPH>
 </GuaranteeAccepted>
 </GuaranteesAccepted>
 </GuaranteesAcceptedType>
 <Start>2015-06-19T00:00:00</Start>
 </Guarantee>
 </Guarantees> `

### Exemplo JSON

`{
   "Guarantee": {
      "AmountPercent": {
         "Amount": "0",
         "CurrencyCode": "EUR",
         "NmbrOfNights": "2",
         "Percent": "0"
      },
      "DeadLine": {
         "OffsetDropTime": "BeforeArrival",
         "OffsetUnitMultiplier": "0",
         "TimeUnitType": "Day"
      },
      "End": "2015-06-25T00:00:00",
      "GuaranteeCode": "2481",
      "GuaranteeDescription": {
         "Description": "Deposito Custo 5",
         "Language": "en",
         "Name": "Deposito Custo 5"
      },
      "GuaranteesAcceptedType": {
         "GuaranteesAccepted": [
            {
               "GuaranteeTypeCode": "CreditCard",
               "RPH": "0"
            },
            {
               "GuaranteeTypeCode": "CompanyNameOrAddress",
               "RPH": "0"
            }
         ]
      },
      "Start": "2015-06-19T00:00:00"
   }
}`

## Para OTA_HotelResRQ

Ao enviar um pedido de reserva, a mensagem tem de ser preenchuda com garantias **RatePlan** de acordo com a política de depósito devolvido em **OTA_HotelAvailResp**
As informações das garantias de depósitos que são desejadas na busca devem ser enviadas no objeto **DepositPayments**
> O pagamento do depósito deve ser enviado em cada objeto **Roomstay**

### Exemplo XML

`<RoomStaysType>
 <RoomStays>
 <RoomStay>
 <Guarantees>
 <Guarantee>
 <GuaranteesAcceptedType>
 <GuaranteesAccepted>
 <GuaranteeAccepted>
 <GuaranteeID>Company Name</GuaranteeID>
 <GuaranteeTypeCode>CompanyNameOrAddress</GuaranteeTypeCode>
 </GuaranteeAccepted>
 </GuaranteesAccepted>
 </GuaranteesAcceptedType>
 </Guarantee>
 </Guarantees>
 </RoomStay>
 </RoomStays>
</RoomStaysType> `

### Exemplo JSON

`{
   "RoomStays": {
      "RoomStay": {
         "Guarantees": {
            "Guarantee": {
               "GuaranteesAcceptedType": {
                  "GuaranteesAccepted": {
                     "GuaranteeAccepted": {
                        "GuaranteeID": "Company Name",
                        "GuaranteeTypeCode": "CompanyNameOrAddress"
                     }
                  }
               }
            }
         }
      }
   }
}`