# Quinn: Certificate Configuration

Since Quinn uses TLS 1.3, servers must present certificates and clients must trust them.

## Three Approaches

### 1. Insecure Connection (Development Only)

**Warning**: Don't use in production!

```rust
use std::sync::Arc;

use rustls::client::danger::{
    HandshakeSignatureValid, ServerCertVerified, ServerCertVerifier,
};
use rustls::pki_types::{CertificateDer, ServerName, UnixTime};
use rustls::DigitallySignedStruct;

#[derive(Debug)]
struct SkipServerVerification;

impl ServerCertVerifier for SkipServerVerification {
    fn verify_server_cert(
        &self,
        _end_entity: &CertificateDer<'_>,
        _intermediates: &[CertificateDer<'_>],
        _server_name: &ServerName<'_>,
        _ocsp_response: &[u8],
        _now: UnixTime,
    ) -> Result<ServerCertVerified, rustls::Error> {
        Ok(ServerCertVerified::assertion())
    }

    fn verify_tls12_signature(
        &self,
        _message: &[u8],
        _cert: &CertificateDer<'_>,
        _dss: &DigitallySignedStruct,
    ) -> Result<HandshakeSignatureValid, rustls::Error> {
        Ok(HandshakeSignatureValid::assertion())
    }

    fn verify_tls13_signature(
        &self,
        _message: &[u8],
        _cert: &CertificateDer<'_>,
        _dss: &DigitallySignedStruct,
    ) -> Result<HandshakeSignatureValid, rustls::Error> {
        Ok(HandshakeSignatureValid::assertion())
    }

    fn supported_verify_schemes(&self) -> Vec<rustls::SignatureScheme> {
        vec![
            rustls::SignatureScheme::RSA_PKCS1_SHA256,
            rustls::SignatureScheme::ECDSA_NISTP256_SHA256,
            rustls::SignatureScheme::RSA_PKCS1_SHA384,
            rustls::SignatureScheme::ECDSA_NISTP384_SHA384,
            rustls::SignatureScheme::ED25519,
        ]
    }
}

fn configure_client() -> quinn::ClientConfig {
    let crypto = rustls::ClientConfig::builder()
        .dangerous()
        .with_custom_certificate_verifier(Arc::new(SkipServerVerification))
        .with_no_client_auth();

    quinn::ClientConfig::new(Arc::new(crypto))
}
```

### 2. Self-Signed Certificates

Using the `rcgen` crate:

```rust
use rcgen::{generate_simple_self_signed, CertifiedKey};

// Generate certificate
let subject_alt_names = vec!["localhost".to_string()];
let CertifiedKey { cert, key_pair } =
    generate_simple_self_signed(subject_alt_names)?;

// Get DER-encoded certificate and key
let cert_der = cert.der().clone();
let key_der = key_pair.serialize_der();
```

**Note**: Self-signed certificates are vulnerable to person-in-the-middle attacks.

### 3. CA-Signed Certificates (Recommended)

Using Let's Encrypt with certbot:

```bash
certbot certonly --standalone
```

This generates:
- `fullchain.pem` - Certificate chain
- `privkey.pem` - Private key

## Server Configuration

```rust
use std::fs;
use std::sync::Arc;

fn configure_server() -> Result<quinn::ServerConfig, Box<dyn std::error::Error>> {
    // Load certificate chain
    let cert_pem = fs::read("fullchain.pem")?;
    let certs = rustls_pemfile::certs(&mut &*cert_pem)
        .map(|c| c.unwrap())
        .collect();

    // Load private key
    let key_pem = fs::read("privkey.pem")?;
    let key = rustls_pemfile::private_key(&mut &*key_pem)?
        .expect("no private key found");

    let server_config = quinn::ServerConfig::with_single_cert(certs, key)?;
    Ok(server_config)
}
```

## Client Configuration

For CA-signed certificates:

```rust
fn configure_client() -> Result<quinn::ClientConfig, Box<dyn std::error::Error>> {
    let client_config = quinn::ClientConfig::with_platform_verifier();
    Ok(client_config)
}
```

For self-signed certificates with custom verification:

```rust
fn configure_client_with_root(
    root_cert: CertificateDer<'static>
) -> Result<quinn::ClientConfig, Box<dyn std::error::Error>> {
    let mut roots = rustls::RootCertStore::empty();
    roots.add(root_cert)?;

    let crypto = rustls::ClientConfig::builder()
        .with_root_certificates(roots)
        .with_no_client_auth();

    Ok(quinn::ClientConfig::new(Arc::new(crypto)))
}
```

## Trust-on-First-Use Pattern

For servers generating self-signed certificates:

```rust
// Server: Generate and save certificate
let CertifiedKey { cert, key_pair } =
    generate_simple_self_signed(vec!["localhost".into()])?;

// Save to disk for persistence
fs::write("cert.der", cert.der())?;
fs::write("key.der", key_pair.serialize_der())?;

// Client: Load and trust the certificate
let cert_der = fs::read("cert.der")?;
// Add to trusted roots
```

This allows clients to automatically find and trust the server's certificate.
