# Android SSL Pinning Bypass with Frida  
## Dynamic HTTPS Interception Techniques

> Mobile Application Security Laboratory  
> Analyst: Omar Haouani  
> Tool: Frida 17.9.5  
> Target APKs: `com.pwnsec.firestorm`, `owasp.mstg.uncrackable3`

---

# Overview

This laboratory demonstrates how to bypass **SSL Pinning** protections in Android applications using **Frida**.

SSL Pinning is a security mechanism used by applications to validate server certificate fingerprints and prevent Man-in-the-Middle (MITM) attacks.  
This lab explores how dynamic instrumentation can bypass these protections to allow HTTPS traffic interception.

---

# Objectives

- Install and configure Frida
- Configure an interception proxy (Burp/Charles)
- Install a custom CA certificate on Android
- Develop a Frida SSL bypass script
- Intercept HTTPS traffic successfully
- Explore advanced native SSL pinning cases

---

# Prerequisites

- Python 3.8+
- pip
- ADB (Android Platform Tools)
- Rooted Android device or emulator
- Frida & frida-server (matching versions)
- Interception proxy:
  - Burp Suite
  - Charles Proxy

---

# Technical Environment

| Component | Specification |
|---|---|
| Frida Client | 17.9.5 |
| Frida Server | 17.9.5 |
| Android Device | Emulator (`emulator-5554`) |
| Architecture | `x86_64` |
| Proxy | Burp Suite / Charles |

---

# Phase 1 — Verifying the Frida Environment

## Verifying Frida Versions

### Commands

```bash id="uj1bf6"
frida --version
```

```bash id="0l87cx"
python -c "import frida; print(frida.__version__)"
```

## Results

- Frida CLI → `17.9.5`
- Frida Python → `17.9.5`

---

## Verifying Device Architecture

### Command

```bash id="zq4e5d"
adb shell getprop ro.product.cpu.abi
```

## Result

```text id="m3e99z"
x86_64
```

---

## Verifying Android Processes

### Command

```bash id="7jv1m3"
frida-ps -U
```

## Observation

The Android emulator is successfully connected and Frida can interact with Android processes.

<img width="390" height="68" alt="1" src="https://github.com/user-attachments/assets/11c01178-a54d-4b66-9eb7-9281b3edc34e" />


---

# Phase 2 — Proxy & CA Certificate Configuration

## Configuring Burp Suite Proxy

1. Launch Burp Suite
2. Configure the proxy listener on:
   - `0.0.0.0:8080`
3. On Android:
   - Settings → Wi-Fi → Modify Network
   - Configure Manual Proxy
4. Enter:
   - Host PC IP address
   - Port `8080`

---

## Installing the CA Certificate

1. Export Burp CA certificate:
   - Proxy → Options → Import/Export CA Certificate
2. Push certificate to Android:

```bash id="l2n5rw"
adb push burp.crt /sdcard/
```

3. Install certificate:
   - Settings → Security → Install from Storage

---

# Phase 3 — Launching Frida on Target Applications

---

## Root Bypass on `com.pwnsec.firestorm`

### Command

```bash id="7xdr0i"
frida -U -f com.pwnsec.firestorm -l bypass_root.js
```

## Results

- `Build.TAGS → release-keys`
- RootBeer detection bypassed
- `Runtime.exec` hooks installed
- Java bypass successfully installed

<img width="312" height="47" alt="2" src="https://github.com/user-attachments/assets/99cd7a29-517e-4484-a534-706c1d47e265" />


---

## SSL Pinning Bypass on `owasp.mstg.uncrackable3`

### Command

```bash id="h3v4bm"
frida -U -f owasp.mstg.uncrackable3 -l bypass_ssl.js
```

## Results

- `SSLContext.init` patched
- `X509TrustManager` patches attempted
- `TrustManagerImpl` patched
- Universal SSL pinning bypass installed

<img width="350" height="477" alt="3" src="https://github.com/user-attachments/assets/ba0ec383-0665-48fc-ba09-f54618adada7" />


---

# Phase 4 — Universal SSL Pinning Bypass Script

The following Frida script implements a universal SSL bypass mechanism.

## Universal SSL Bypass Script

```javascript id="teom8n"
Java.perform(function () {

    console.log("[+] Universal SSL Pinning Bypass starting...");

    // 1. Hook SSLContext
    var SSLContext = Java.use("javax.net.ssl.SSLContext");

    SSLContext.init.overload(
        '[Ljavax.net.ssl.KeyManager;',
        '[Ljavax.net.ssl.TrustManager;',
        'java.security.SecureRandom'
    ).implementation = function (km, tm, sr) {

        console.log("[+] SSLContext.init patched");

        return this.init(km, tm, sr);

    };

    // 2. Hook X509TrustManager
    var X509TrustManager = Java.use(
        "javax.net.ssl.X509TrustManager"
    );

    var TrustManagerFactory = Java.use(
        "javax.net.ssl.TrustManagerFactory"
    );

    // 3. Hook TrustManagerImpl (Conscrypt)
    try {

        var TrustManagerImpl = Java.use(
            "com.android.org.conscrypt.TrustManagerImpl"
        );

        TrustManagerImpl.verifyChain.overload(
            '[Ljava.security.cert.X509Certificate;',
            'java.lang.String',
            'java.lang.String'
        ).implementation = function (
            chain,
            authType,
            host
        ) {

            console.log(
                "[+] TrustManagerImpl.verifyChain bypassed for: " + host
            );

            return [];

        };

    } catch (e) {

        console.log("[-] TrustManagerImpl not found: " + e);

    }

    // 4. Hook CertificatePinner (OkHTTP)
    try {

        var CertificatePinner = Java.use(
            "okhttp3.CertificatePinner"
        );

        CertificatePinner.check.overload(
            'java.lang.String',
            'java.util.List'
        ).implementation = function (
            hostname,
            peerCertificates
        ) {

            console.log(
                "[+] OkHTTP CertificatePinner bypassed for: " + hostname
            );

            return;

        };

    } catch (e) {

        console.log("[-] OkHTTP not found");

    }

    console.log("[+] Universal SSL pinning bypass installed");

});
```

<img width="925" height="413" alt="4" src="https://github.com/user-attachments/assets/e6cff508-9e51-4c5c-978e-a38bbc493499" />


---

# Phase 5 — Framework Variants & Specific Targets

| Framework / Library | Target Class | Hook Method |
|---|---|---|
| OkHTTP | `okhttp3.CertificatePinner` | `check()` |
| TrustManager | `javax.net.ssl.X509TrustManager` | `checkServerTrusted()` |
| Conscrypt | `com.android.org.conscrypt.TrustManagerImpl` | `verifyChain()` |
| Apache HttpClient | `org.apache.http.conn.ssl.SSLSocketFactory` | `createSocket()` |
| WebView | `android.webkit.WebViewClient` | `onReceivedSslError()` |

<img width="930" height="407" alt="5" src="https://github.com/user-attachments/assets/9c8c6488-2961-4319-9e62-6a4b3b6feb9d" />


---

# Phase 6 — Advanced Case: Native SSL Pinning (BoringSSL/OpenSSL)

Some applications implement SSL pinning directly in native code (`C/C++`).

---

## Detecting Native Exports

### Command

```bash id="jlwm2z"
frida -U -f com.target.app --runtime=v8 -q --eval '
var exports = Module.enumerateExportsSync();

exports.forEach(function(e) {

    if (
        e.name.indexOf("ssl") !== -1 ||
        e.name.indexOf("SSL") !== -1
    ) {

        console.log(e.name);

    }

});
'
```

---

## Hooking OpenSSL Functions

```javascript id="qsnhzz"
Interceptor.attach(

    Module.findExportByName(
        "libssl.so",
        "SSL_CTX_set_custom_verify"
    ),

    {

        onEnter: function (args) {

            console.log(
                "[+] SSL_CTX_set_custom_verify called"
            );

        },

        onLeave: function (retval) {

            retval.replace(ptr(0)); // Force success

        }

    }

);
```

<!-- IMAGE 6 HERE -->

---

# Phase 7 — Validation & Deliverables

## Validation Checklist

- HTTPS traffic visible inside proxy
- Requests and responses decrypted
- No SSL errors inside the application

---

## Expected Deliverables

- Working Frida SSL bypass script
- Screenshots of intercepted traffic
- Technical analysis report

---

# Troubleshooting (FAQ)

| Problem | Solution |
|---|---|
| HTTPS traffic still encrypted | Verify CA certificate installation |
| Application detects proxy | Use VPN or port redirection |
| Script cannot find classes | Verify package & method names |
| Frida version mismatch | Align client/server versions |
| Native pinning still active | Use Frida Stalker or native interceptors |

---

# Exploitation Workflow

```text id="4mx7jn"
Android Device + Burp Proxy
            ↓
CA Certificate Installed
            ↓
frida-server Running
            ↓
Frida SSL Bypass Script
            ↓
Hooking:
- SSLContext
- X509TrustManager
- CertificatePinner
            ↓
HTTPS Traffic Successfully Decrypted
```

<!-- IMAGE 7 HERE -->

---

# Developer Recommendations

To better protect Android applications against SSL bypass techniques:

1. Use native SSL pinning (BoringSSL/OpenSSL)
2. Detect Frida processes and ports
3. Rotate pinned certificates periodically
4. Use Android Keystore for key storage
5. Verify runtime integrity
6. Implement security reporting mechanisms

---

# Checklist

- [x] Frida installed on PC
- [x] `frida-server` deployed on emulator
- [x] Burp proxy configured (`0.0.0.0:8080`)
- [x] CA certificate installed
- [x] SSL bypass script developed
- [x] Successful bypass on `owasp.mstg.uncrackable3`
- [x] HTTPS traffic intercepted & decrypted

---

# Conclusion

This laboratory demonstrated:

1. The weakness of Java SSL pinning against dynamic instrumentation
2. The effectiveness of universal Frida bypass scripts
3. The importance of implementing native pinning protections
4. The necessity of layered defense mechanisms

SSL pinning bypass remains a critical skill in mobile penetration testing and Android security research, enabling deep inspection of encrypted application traffic.

---

# Resources

- Frida Documentation
- OWASP Mobile Top 10
- Burp Suite

---

# Author

**Omar Haouani**  
Mobile Application Security Laboratory  
20 May 202





