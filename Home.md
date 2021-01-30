## Differences

- Swiss Banks support (camt.053,camt.054, pain.001)
- Added Support for PKCS11 SmartCards/Smarttokens.
- key directory can be chosen in configuration file

Security Consideration (changes to original framework): 
- Private Keys and Certificates are stored encrypted, password protected. Not saved in a serialized Object in plaintext for later use.
- Private Key and Certificates are always read from the key storage, not from a saved Object in plaintext. 
- Password needs to be input manually


## Setup
- First step is to contact your bank to request EBICS access and sign the needed documents.
- They might ask for an IP address and only allow requests from this address.
- Find your banks EBICS parameters, eg [EBICS parameters for Zürcher Kantonalbank ](https://www.zkb.ch/media/dok/efinance/ebics-verbindungsparameter.pdf) (in German) 
- In addition your bank will provide you with more parameters such as user id.
- Put those parameters in the `ebics.txt` properties file

## Compile the project


      mvn install

      mvn exec:java  -Dexec.mainClass=org.kopi.ebics.client.EbicsClient -Dexec.args="--help"

## Usage
Once you configured `ebics.txt` you can create the user and send the `INI` and `HIA` request.

      mvn exec:java  -Dexec.mainClass=org.kopi.ebics.client.EbicsClient -Dexec.args="--create"

      mvn exec:java  -Dexec.mainClass=org.kopi.ebics.client.EbicsClient -Dexec.args="--ini --hia"

Then you need to print the generated initialization letters, they are generated in text format, you can convert them to PDF if you prefer:
The letter are in `./client/users/<userId>/letters/`

    recode utf-8..latin1 < A005Letter.txt | enscript  --output=-  | ps2pdf - > A005Letter.pdf
    recode utf-8..latin1 < E002Letter.txt | enscript  --output=-  | ps2pdf - > E002Letter.pdf
    recode utf-8..latin1 < X002Letter.txt | enscript  --output=-  | ps2pdf - > X002Letter.pdf

Print them and send them to your bank. They will then compare the letters with the INI and HIA request you sent and activate your account.

Please note: If you are using PCKS11 mode, you need to issue the `--letters` command after you created the certificates on the Smart Token.


After this you can send the `HPB` request to fetch the bank parameters.

    mvn exec:java  -Dexec.mainClass=org.kopi.ebics.client.EbicsClient -Dexec.args="--hpb"

Then you need to compare the if the bank encryption keys from the `HPB` request match with the keys you see in your documents.

Now the client is ready to use, you can fetch the account data with a `Z53` request (camt.053)

    mvn exec:java  -Dexec.mainClass=org.kopi.ebics.client.EbicsClient -Dexec.args="--z53 -o z53.zip"

You can send a payment file with `Pain.001.xml` format

    mvn exec:java  -Dexec.mainClass=org.kopi.ebics.client.EbicsClient -Dexec.args="--xe2 -i pain001.xml"

## PKCS11 Usage

The Private Keys need to be generated with another tool, not supported through this JAVA code.

Steps to use a Crypto Smarttoken
Configure `ebics.txt` with additional parameters, choose your own pkcs11 module, in this case it's configured using openSC

    keyDir=use-hsm
    pkcs11.module.path=name = SmartCard\nlibrary = /usr/lib/opensc-pkcs11.so

    mvn exec:java  -Dexec.mainClass=org.kopi.ebics.client.EbicsClient -Dexec.args="--create"

Create the Private keys on the SmartCard, Please follow exactly the naming convention of the LABEL
example userID = CH1111  -> Label = CH1111-A005.

    pkcs11-tool  --keypairgen --key-type rsa:2048 --id 45 --label userID-A005 --login
    pkcs11-tool  --keypairgen --key-type rsa:2048 --id 46 --label userID-X002 --login
    pkcs11-tool  --keypairgen --key-type rsa:2048 --id 47 --label userID-E002 --login

Now create the selfsigned certificates and store them on the Smartcard. 
Open openssl engine (just type openssl in the cmd line) and enter

    req -engine pkcs11 -keyform engine -new -key 45 -sha256 -x509 -days 3650 -out certA005.pem

Exit Openssl engine and store back the certificate into the Smartcard

    pkcs15-init --store-certificate certA005  -a 01 --id 45 --label userID-A005  

(note that the AuthID (e.g. 0.1) can be found from the generated key on your Smartcard, you can list all key objects with pkcs15-tool -D)

Repeat this process for the X002 and E002 keys

Now create the letters

    mvn exec:java  -Dexec.mainClass=org.kopi.ebics.client.EbicsClient -Dexec.args="--letters"

More information on how to use pkcs11 tools can be found on OpenSC (https://github.com/OpenSC/OpenSC/wiki/Using-pkcs11-tool-and-OpenSSL)


## EBICS configuration file
   
Use Smartcard

    keyDir=use-hsm
    pkcs11.module.path=name = SmartCard\nlibrary = /usr/lib/opensc-pkcs11.so

Following will specify the folder where your keys are stored on PC , not SmartCard.

Use Default directories 

    keyDir=default

Use Custom directory

    keyDir=/home/youruser/xyz
