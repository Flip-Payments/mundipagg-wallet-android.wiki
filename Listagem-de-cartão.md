
A listagem de cartão de créditos é feita a partir de uma consulta na API.

Uma maneira fácil e rápida de realizar essa consulta é:

#### Implementar a interface `CreditCardListCallbackInterface`

```java
public class ListCreditCardsActivity extends AppCompatActivity implements CreditCardListCallbackInterface {
    // code code code
}
```
#### Adicionar os 3 métodos da interface:

Método | Parâmetro | Status Code
--- | --- | ---
paymentResponseSuccess | PaymentResponse | 200 - 202
clientError | ClientErrorWrapper | 400 - 404
genericError | Throwable | 500 - XXX

Exemplo:
```java
@Override
public void onSuccess(CreditCardListResponse response) {
   // code code code
}

@Override
public void responseServerError(CreditCardListResponse object, Response<CreditCardListResponse> response) {
   // code code code
}

@Override
public void onError(Throwable t) {
   // code code code
}
```

#### Realizando a chamada na API

```java
new CreditCardServiceLayer(this).getCreditCards(this);
```
> new CreditCardServiceLayer(SEU_CONTEXT).getCreditCards(CREDIT_CARD_LIST_CALLBACK_INTERFACE);

Ao realizar essa chamada, será exibido um `Dialog` com a mensagem **Carregando os cartões..**. Caso você não queira que a SDK exiba essa mensagem, você pode rodar toda a chamada em background da seguinte forma:

```java
new CreditCardServiceLayer(this, true).getCreditCards(this); // activity and disable feedback
```

ou

```java
CreditCardServiceLayer cardLayer = new CreditCardServiceLayer(this);
cardLayer.disableFeedback();
cardLayer.getCreditCards(this);
```

#### Obtendo os cartões no sucesso

Os cartões de crédito podem ser acessados no método `onSuccess`

```java

@Override
public void onSuccess(CreditCardListResponse response) {
     response.getData(); // credit cards
}
```
