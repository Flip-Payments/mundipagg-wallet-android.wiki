Para adicionar um cartão ao seu cliente, você precisará:

**Criar o cartão de crédito**

```java

// crie o novo cartão
NewCreditCard newCreditCard = new NewCreditCard();
newCreditCard.setNumber("1234123412341234"); // 1234 1234 1234 1234
newCreditCard.setSecurityCode("789"); // cvv
newCreditCard.setExpMonth("11");
newCreditCard.setExpYear("18");
newCreditCard.setHolderName("anakin skywalker");

// após criar o cartão, você precisa criar um endereço de cobrança
BillingAddress address = new BillingAddress();
address.setStreet("Malibu Point");
address.setNumber("10880");
address.setZipCode("90265");
address.setNeighborhood("Central");
address.setCity("Malibu");
address.setState("CA");
address.setCountry("US");

// vincule o endereço de cobrança ao cartão
newCreditCard.setBillingAddress(address);
```

**Validar cartão**

É possível realizar a validação do cartão com a seguinte opção:

```java
 newCreditCard.verifyCard(true);
```

Com esta opção habilitada, ao tentar cadastrar um cartão será feita uma cobrança no cartão seguido de um cancelamento desta cobrança.

Caso não seja possível efetuar uma cobrança no cartão, será retornado uma exceção. 

> `CardVerificationException`


**Passe para o cartão novo para a SDK**

> Não esqueça de implementar a `CreateCreditCardCallback`

```java
public class ScanCreditCardActivity extends DemoBaseActivity implements CreateCreditCardCallback {

    // resto do código
    
    public void onUserClickOk() {
        // após ter criado o cartão e implementado a interface
        new CreditCardServiceLayer(this).create(newCreditCard, this);
    }

    @Override
    public void onSuccess(CreateCreditCardResponse response) {
        // cartão adicionado com sucesso
    }

    @Override
    public void onError(Throwable t) {
        // errou feio, errou rude
    }

}
```

