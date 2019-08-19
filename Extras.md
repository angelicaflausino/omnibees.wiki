# Políticas de Extras Adicionais
O valor total na reserva não deve incluir o valor do total do serviço. O cálculo é feito pelo Omnibees serviço web.
Só é necessário retornar o objeto e informar a quantidade, que só se aplica aos preços por estadia. 
> Para saber o que o serviço pode aplicadar na tarifa do quarto. O serviço RPH deve ser utilizado.

![Diagrama de Classes](https://github.com/angelicaflausino/omnibees/blob/master/7.png)

## Exemplo XML
> Apenas serviços com RPH: 2444 e 2445 pode ser aplicado para avaliar 12274 e quarto 5825

`<RoomRate>
 <RatePlanID>12274</RatePlanID>
 <RoomID>5825</RoomID>
 <ServiceRPHs>
 <ServiceRPH>
 <IsPerRoom>true</IsPerRoom>
 <RPH>2444</RPH>
 </ServiceRPH>
 <ServiceRPH>
 <IsPerRoom>true</IsPerRoom>
 <RPH>2445</RPH>
 </ServiceRPH>
 </ServiceRPHs>
</RoomRate> `

> Serviço com RPH: 2443 não pode ser aplicado para avaliar 12274 e sala 5825

`<Services>
 <Service>
 <ID>2443</ID>
 <Price>
 <Price>
 <AmountAfterTax>10.00</AmountAfterTax>
 <AmountBeforeTax>10.00</AmountBeforeTax>
 <CurrencyCode>EUR</CurrencyCode>
 </Price>
 </Price>
 <ServiceCategoryCode>1</ServiceCategoryCode>
 <ServiceDescription>
 <Language>en</Language>
 <Name>Pequeno Almoçoo</Name>
 </ServiceDescription>
 <ServicePricingType>PerPersonPerNight</ServicePricingType>
 <ServiceRPH>2443</ServiceRPH>
 </Service> `

> Serviço com RPH: 2444 pode ser aplicado para taxa 12274 e sala 5825

` <Service>
 <ID>2444</ID>
 <Price>
 <Price>
 <AmountAfterTax>400.00</AmountAfterTax>
 <AmountBeforeTax>400.00</AmountBeforeTax>
 <CurrencyCode>EUR</CurrencyCode>
 </Price>
 </Price>
 <ServiceDescription>
 <Description>Fraçês de 1980</Description>
 <ImageURL>http://media.omnibees.loc/Images/1814/Extras/22709.png</ImageURL>
 <Language>en</Language>
 <Name>Champagnee</Name>
 </ServiceDescription>
 <ServicePricingType>PerRoomPerStay</ServicePricingType>
 <ServiceRPH>2444</ServiceRPH>
 </Service> `

> Serviço com RPH: 2445 pode ser aplicado para taxa 12274 e sala 5825

`<Service>
 <ID>2445</ID>
 <Price>
 <Price>
 <AmountAfterTax>60.00</AmountAfterTax>
 <AmountBeforeTax>60.00</AmountBeforeTax>
 <CurrencyCode>EUR</CurrencyCode>
 <End xsi:nil="true" />
 <Start xsi:nil="true" />
 </Price>
 </Price>
 <ServiceCategoryCode>2</ServiceCategoryCode>
 <ServiceDescription>
 <ExtensionData />
 <Description>Half board</Description>
 <Language>en</Language>
 <Name>Half board</Name>
 </ServiceDescription>
 <ServicePricingType>PerRoomPerNight</ServicePricingType>
 <ServiceRPH>2445</ServiceRPH>
 </Service>
</Services>`