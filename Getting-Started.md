# Primeiros passos

Para iniciar a integração com a Wallet, você deve seguir os primeiros passos:

+ Informar o id da sua conta na Mundipagg
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="your.package.application">
    <application
            android:name=".DemoApplication"
            android:allowBackup="true"
            android:icon="@mipmap/ic_launcher"
            android:label="@string/app_name"
            android:supportsRtl="true"
            android:theme="@style/AppTheme">

            <!-- your code -->
            <!-- Mundipagg's token to access API -->
            <meta-data
                android:name="MundipaggAccount"
                android:value="f99c509a-dd97-4e3f-9ba2-5d2c020647f6" />

    </application>
</manifest>
```


+ Invocar o método `init` da MundipaggWallet

```java
public class DemoApplication extends CorePermissionsApplication {

    @Override
    public void onCreate() {
        super.onCreate();

        MundipaggWallet.init(this);
        MundipaggAccount.getInstance().setCustomerId("cus_G2gE9gdipSGalVYJ"); // seu customer id deve ser passado 
    }
}

```



