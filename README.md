SMTP connector configuration mule:

    <email:smtp-config name="Email_SMTP" doc:name="Email SMTP" doc:id="fd4ccd3b-11e4-4f45-9690-424ea3c09b5f" >
        <email:smtp-connection host="smtp.gmail.com" port="587" user="sudeshnastar.26@gmail.com" password="<your app password>" timeoutUnit="MINUTES">
            <email:properties >
                <email:property key="mail.smtp.starttls.enable" value="true" />
            </email:properties>
        </email:smtp-connection>
    </email:smtp-config>

<email:send doc:name="Send" doc:id="9ac5e134-4a38-4a38-bee9-fd9dd227c141" config-ref="Email_SMTP" fromAddress="sudeshnastar.26@gmail.com" subject="TEST">
            <email:to-addresses >
                <email:to-address value="ananddwivedi.sf@gmail.com" />
            </email:to-addresses>
        </email:send>

You need to create an app password for your gmail account then use it to send email from any app.Use this url to create one.
https://myaccount.google.com/apppasswords
