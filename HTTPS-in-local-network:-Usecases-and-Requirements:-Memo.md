# Overview of the new requirements section 

- Terminology
    - 要追加・修正
- Functional requirements
    - Guarantee of Device Trustworthiness
        - PAKEやWeb PKIも候補に入るように。
    - Device Identification
        - 直接URL入力やフィッシング対策を想定して名前は短く誤読しないものが望ましい、物理デバイスとUAに表示されているデバイスが一致していることが確認できるのが望ましい等
    - Notice to User and User’s Approval
        - (勝手にcross-originアクセスが発生しないようにユーザ承認が噛むべき) 
    - Certificate Management:
        - (従来どおり)
    - Device Discovery:
        - Web service側がDevice URLを知らない場合、discovery機能を持っていても良い。
- Non-functional requirements
    - Security:
        - 証明書発行承認・発行などに縛られないように変更
    - Privacy:
        - パブリックDNS使わないでもよい、デバイス固有の一意な情報を使わないようにしたほうがよい（証明書を使うなら動的発行にしたほうがよい）等
    - User Experience:
        - (従来通り)
    - Availability:
        - イントラネットのみでも使えてよい
    - Scalability:
        - CTログを緩和する必要があるかも

# 3. Requirements

This section outlines functional and non-functional requirements of HTTPS/WSS usage in local network represented in #2 Use cases.

Functional requirements consist of guarantee of device trustworthiness, device identification, notice to user and user’s approval, device discovery, and certificate management.

Non-functional requirements address security, privacy, availability, scalability, and user experience aspects of HTTPS/WSS usage in local network.

## 3.1. Terminology

A **user agent (UA)** is a web browser on a user’s PC, smartphone, tablet and so on, which is connected to a local network.

A **device** is in the same local network as the UA, capable of HTTPS/WSS server, compliant with the requirements described in this section below.

A **web service** is hosted on the internet and whose frontend page is loaded on the UA, which accesses to the device with HTTPS or WSS on the local network.

A **Web PKI certificate** is a TLS server certificate which can chain up to a root CA (Certificate Authority) trusted by the UA (preinstalled on the UA).

A **non-Web PKI certificate** is a TLS server certificate which cannot chain up to the root CA, or a self-signed certificate.

A **public CA** is a CA which issues Web PKI certificates.

A **private CA** is a CA which issues non-Web PKI certificates.

 
## 3.2. Functional Requirements

### 3.2.1. Guarantee of Device Trustworthiness

The UA access the device with HTTPS/WSS in all of the use cases above. If the UA cannot trust the device’s TLS server certificate, the UA shows a warning message which means the device cannot be trusted or dangerous. To avoid it, the device shall have a way to prove its trustworthiness to the UA. Getting a Web PKI certificate is one of the ways to prove the device trustworthiness but the Web PKI certificate is only for global unique domains, which must be registered in public DNS servers. Therefore, if you want to use a memorable simple private domain name (e.g., “myprinter.local”) or do not want to register the device name to the public DNS server because of privacy concerns, you had better not use the Web PKI certificate for the device. Considering this, the device and the UA shall meet the following requirement:

- The device and/or the UA shall have one of the following features or methods:
    - The device has a Web PKI certificate (The device have a way to get and use a Web PKI certificate).
    - The device has a non-Web PKI certificate which can be regarded as a trusted one by the UA based on the user and/or the web service’s approval (The device has a way to get and use a non-Web PKI certificate and the UA has some ways to regard the certificate as a trusted one with complementary methods (e.g., the user and/or the web service’s approval).
    - The device does not have a certificate but the UA has a way to validate and trust the device without any certificates (e.g., by using a PSK (pre-shared key) or an RPK (raw public key), which is shared to the UA with a secure way).

### 3.2.2. Device Identification

In case that the user input the device URL to the address bar of the UA directly (UC-07) or the UA shows the popup window to the user to get the user's approval (UC-02, UC-03), the user may be able to recognize that the device URL displayed or input on the UA indicates the real device on the local network. In particular, the device and/or the UA shall meet the following requirements:

- The device identifier (domain name) should be memorable and short enough not to misrecognize for anti-phishing.
- The device and the UA should have a pairing method by using the physical device interface (e.g., pushing a specific button on the device to start the pairing, showing the PIN code for the pairing on the device’s display).

### 3.2.3. Notice to User and User’s Approval

The web service loaded on the UA should not be able to access the device without notice to the user and the user's approval especially in case of the first time to access the device. In addition, when the device does not, or cannot, use a Web PKI certificate, the UA should not trust an alternative identifier (e.g., non-Web PKI certificate, PSK, RPK) without user’s approval because there is no trust anchor for the identifier. Considering these cases, the UA shall meet the following requirement:

- When the web service requests the UA to access the device in local network, the UA shall show a popup window to get the user’s approval and shall permit the access only if the user approve the access.
- When the device does not use a Web PKI certificate for HTTPS/WSS communication, the UA shall have a way to get user’s approval to trust an alternative identifier (e.g., non-Web PKI certificate, PSK, RPK).

### 3.2.4. Certificate Management

When the device gets and uses a TLS server certificate for HTTPS or WSS communication, the CA, UA and the device shall meet the following requirements:

- The CA, which issues certificates for devices, shall be able to revoke the certificates.
- The UA shall be able to detect the revocation of the device’s certificate.
- The device shall be able to refresh the certificate at any time.

### 3.2.5. Device Discovery

As described in UC-02 and UC-03, the web service may not know the device URL in advance. In this case, the UA shall meet the following requirements:

- The UA shall be able to discover the presence of devices in the same local network.
- The UA shall be able to obtain the endpoint URL of the device which has the scheme https: or wss:.
- When the UA find multiple devices, the UA shall be able to show the selector interface to show the list of the devices and allow the user to select one specific device.
 
## 3.3. Non-Functional Requirements

### 3.3.1. Security

- If the device uses a TLS server certificate for HTTPS/WSS communication, the certificate issuance and renewal steps shall prevent passive network eavesdroppers from learning messages related to identification or certificate passed among the system components (the CA, the device, the UA and the web service).
- If the device uses a TLS server certificate for HTTPS/WSS communication, the certificate issuance and renewal steps shall prevent active network attackers from impersonating a device and observing or altering data intended for the CA or the UA.
- If the device does not use a TLS server certificate, alternate steps for the UA to initiate a TLS session to the device (e.g., sharing and using a PSK or a RPK) shall prevent passive network eavesdroppers from getting the PSK or the private key of the RPK.
- If the device does not use a TLS server certificate, alternate steps for the UA to initiate a TLS session to the device (e.g., sharing and using a PSK or a RPK) shall prevent active network attackers from impersonating a device and observing or altering the keys for the UA.
- Device identification (e.g., the pairing method mentioned above) shall prevent passive network eavesdroppers from learning messages related to identification.
- Device identification and device discovery (if the UA supports it) shall prevent active network attackers from impersonating a device and observing or altering data intended for the CA or the UA.

### 3.3.2. Privacy

Especially when the user allows the web service to access the device for private use, the user privacy shall be protected against the web service. In this case, the UA and the device shall meet the following requirements:

- When the UA supports device discovery functionality mentioned above and the UA finds multiple devices, UA shall disclose only one device selected by the user.
- To avoid disclosing the device name and the IP address to the internet, the device should be able to use a private domain name.
- To avoid user tracking through the use of the device, the device identifier (e.g., a TLS server certificate for the device) should not be fixed and preinstalled. Therefore, when the device uses a TLS server certificate for HTTPS/WSS communication, the device should be able to get the certificate dynamically after shipping and refresh it at any time.

### 3.3.3. User Experience

- The UA should minimize user’s interaction for device identification as much as possible.
- If the device uses a TLS server certificate for HTTPS/WSS communication, the procedure of certificate issuance and renewal should be automated as much as possible so that the user’s interaction can be minimized.

### 3.3.4. Availability

As described in UC-07, even if the device and the UA get temporarily disconnected from the internet, the UA and the device should be able to communicate with each other on the local network. Therefore, the device and the local network system shall meet the following requirements:

- When the device has a private domain name (e.g., *.local, *.home.arpa) or a private IP address, a private CA a TLS server certificate for the device shall be able to be issued.
- The device has a public domain name and the local network system provides the UA with the way to resolve the public domain name without the internet connection (without public DNS servers).

### 3.3.5. Scalability

When the device uses a Web PKI certificate for HTTPS/WSS communication, the number of requested certificates is significantly larger than the number of existing certificates for public web servers due to the vast nature of IoT devices. Therefore, the CA may meet the following requirement: 

- If the device uses a Web PKI certificate for HTTPS/WSS communication, the CA may be able to be exempted to preserve CT (certificate transparency) logs for the devices.

