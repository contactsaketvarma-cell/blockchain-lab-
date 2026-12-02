# Hash links vs. digital signatures (Java lab)

Shows that hash links detect edits but can be repaired by an attacker, while a
digital signature on the transaction cannot be repaired without the private key.

Requires: JDK 17+ and Maven 3.8+ (Maven downloads Jackson and JUnit on first run).

## Run
    mvn test                       # JUnit 5 tests
    mvn compile exec:java          # Swing GUI
    mvn compile exec:java -Dexec.mainClass=chainlab.Main    # console demo

In IntelliJ or Eclipse, open the folder as a Maven project and run
`chainlab.ui.App` (GUI), `chainlab.Main` (console) or the tests.

## Technologies used
| Component            | Technology                                   | Where                    |
|----------------------|----------------------------------------------|--------------------------|
| GUI                  | Swing                                        | ui/App.java              |
| Hashing              | java.security.MessageDigest (SHA-256)        | Crypto.java              |
| Digital signatures   | java.security.Signature (SHA256withECDSA)    | Crypto.java              |
| Key generation       | java.security.KeyPairGenerator (EC, P-256)   | Crypto.java              |
| Key storage          | Java KeyStore (PKCS12, password protected)   | KeyStoreManager.java     |
| Serialization        | Jackson (jackson-databind)                   | ChainJson.java           |
| Testing              | JUnit 5                                      | src/test/java/chainlab   |

## GUI walkthrough
1. Generate Alice and Bob (key pairs).
2. Sign and add a few blocks.
3. Validate: all hash, link and signature columns show OK.
4. Alter an amount, then Validate: Hash ok and Signature show FAIL for that block.
5. Recalculate hashes, then Validate: Hash and Link return to OK, Signature still FAILs.

File menu: export/import the chain as JSON (tampered state is preserved, so you can
export a "repaired" chain and re-validate it) and save/load identities in a KeyStore.

## Note on the KeyStore
A production keystore holds a PrivateKeyEntry with an X.509 certificate. To stay within
the JDK, each identity is stored as password-protected PKCS12 entries (name, private key,
public key). Mention this simplification in your report.
