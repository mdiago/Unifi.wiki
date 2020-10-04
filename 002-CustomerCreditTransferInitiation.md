## CustomerCreditTransferInitiation

Mensaje que el deudor envía a su entidad ya sea en nombre propio o a través de un presentador para proceder al pago a uno o varios acreedoresen otra entidad de crédito. 

### Ejemplo de creación de una remesa de Transferencias

```C#

var remesa = new CustomerCreditTransferInitiation()
{
    MessageIdentification = "00001",
    CreationDateTime = DateTime.Now,                     // Fecha creación
    RequestedExecutionDate = DateTime.Now.AddDays(15),   // Fecha abono 
    Creditor = new CustomerCreditTransferInitiationParty()
    {
        Identification = "B12959755000",
        Name = "IRENE SOLUTIONS SL",
        BIC =  "CCRIES2AXXX",
        IBAN = "PT8831127473172724320199",
    },
    CreditTransferTransactions = new System.Collections.Generic.List<CustomerCreditTransferInitiationPayment>()
{
    new CustomerCreditTransferInitiationPayment()
    {
        Currency = "EUR",
        Amount = 181.50m,
        MandateIdentification = "000000000001",
        Creditor = new CustomerCreditTransferInitiationParty()
        {
            Name = "FULANO SOTANEZ MENGANEZ",
            BIC =  "CCRIES2AXXX",
            IBAN = "IT1831127471252723233564",
        },
        RemittanceInformation = new string[1] { "IRENE SOLUTIONS, S.L , factura  000001" }
    }
  }
};

var xml = remesa.GetXml();

File.WriteAllText(@"C:\Users\usuario\Downloads\transferencias.xml", Encoding.UTF8.GetString(xml));  

```



