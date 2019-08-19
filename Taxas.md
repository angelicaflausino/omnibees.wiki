# Políticas de Taxas
A taxa pode ser um valor ou um percentual e pode ser cobrado como:
* Por noite, por quarto
* Por noite, por pessoa
* Por estadia por quarto
* Por estadia por pessoa

![Diagrama de Classes](https://github.com/angelicaflausino/omnibees/blob/master/3.png)

## Exemplos XML
### Estadia por quarto - porcentagem
`<TaxPolicies>
 <TaxPolicy>
 <ExtensionData />
 <CurrencyCode>EUR</CurrencyCode>
 <Description>Tax service</Description>
 <ID>585</ID>
 <IsPerNight>false</IsPerNight>
 <IsPerPerson>false</IsPerPerson>
 <IsPerRoom>true</IsPerRoom>
 <IsPerStay>true</IsPerStay>
 <IsValuePercentage>true</IsValuePercentage>
 <Name>Tax service</Name>
 <Value>5.00</Value>
 </TaxPolicy>
</TaxPolicies>`

### Estadia por quarto - valor
`<TaxPolicies>
 <TaxPolicy>
 <ExtensionData />
 <CurrencyCode>EUR</CurrencyCode>
 <Description>Tax service</Description>
 <ID>587</ID>
 <IsPerNight>false</IsPerNight>
 <IsPerPerson>false</IsPerPerson>
 <IsPerRoom>true</IsPerRoom>
 <IsPerStay>true</IsPerStay>
 <IsValuePercentage>false</IsValuePercentage>
 <Name>Tax service</Name>
 <Value>5.00</Value>
 </TaxPolicy>
</TaxPolicies>`

### Por noite por pessoa - porcentagem
`<TaxPolicies>
 <TaxPolicy>
 <ExtensionData />
 <CurrencyCode>EUR</CurrencyCode>
 <Description>Tax service</Description>
 <ID>586</ID>
 <IsPerNight>true</IsPerNight>
 <IsPerPerson>true</IsPerPerson>
 <IsPerRoom>false</IsPerRoom>
 <IsPerStay>false</IsPerStay>
 <IsValuePercentage>true</IsValuePercentage>
 <Name>Tax service</Name>
 <Value>5.00</Value>
 </TaxPolicy>
</TaxPolicies>`