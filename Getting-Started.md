# Primeiros passos

Para iniciar a integração com a Wallet, você deve seguir os primeiros passos:
+ Invocar o método `init` da MundipaggWallet

```java
public class DemoApplication extends CorePermissionsApplication {

    @Override
    public void onCreate() {
        super.onCreate();

        MundipaggWallet.init(token);
        MundipaggAccount.getInstance().setCustomerId("customerId"); // seu customer id deve ser passado 
    }
}

```



