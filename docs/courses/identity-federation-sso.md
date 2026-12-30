# SSO and federation: SAML, OIDC, SCIM and Golden SAML

How one IdP is trusted by many apps: SAML assertions and XML signatures, signature wrapping, OIDC, keys and metadata, sessions, SCIM, conditional access, and Golden SAML.

Security · Core · 16 lessons · about 190 minutes · https://devdump.katkode.com/courses/identity-federation-sso

Why it matters: Identity is 27% + IAM 28% of postings (jobs.md); CISSP Domain 5; 'identity as the perimeter' is listed as a gap a CS curriculum misses. Renamed from draft saml-sso-federation and widened with SCIM and session management.

Prerequisites: [API security, OAuth and JWT](https://devdump.katkode.com/courses/api-oauth-jwt.md)

## What you will learn

- Read a SAML response and explain what each part (Issuer, Subject, Conditions, statements, signature) promises
- Validate a SAML response completely: signature, issuer key, audience, recipient, request, time and replay
- Explain XML signature wrapping and the ruby-saml bypass, and what fixes the bug class
- Map every SAML check to its OIDC equivalent and say which risks OIDC removes and which it keeps
- Manage federation trust: metadata, key rollover, session lifetimes, logout signals and SCIM deprovisioning
- Explain conditional access as a decision at token issuance and how session binding closes the gap after it
- Detect and recover from Golden SAML and rogue trusts using IdP and app log correlation and double key rotation
- Use the GitLab, SolarWinds and Okta 2023 cases to explain how federation fails in practice

## Lesson 1: One login, many apps: identity providers, service providers and trust

Picture Ana, who has just joined a company of 200 people. On day one Ana needs mail, chat, payroll, the code host, the cloud console and about 25 more web apps. If each app keeps its own passwords, Ana has 30 passwords, 30 login forms to phish, and the company has 30 places to enforce MFA and 30 accounts to remove on the day Ana leaves.

The authentication course ended with **SSO** (single sign-on) at a glance: one login, many apps. The API, OAuth and JWT course built the OpenID Connect ID token. This course opens the machinery between those two: how one company's login is trusted by dozens of apps, how that trust is set up, checked, kept in step and, when it fails, abused.

The vocabulary, used through the whole course:

- **Identity provider (IdP)**: the service that authenticates users and vouches for them. Examples: Okta (an identity company's cloud service), Microsoft Entra ID (Microsoft's cloud directory, called Azure Active Directory until Microsoft renamed it in 2023) and **AD FS** (Active Directory Federation Services, a Windows Server role that issues sign-in tokens for users in an on-premises Active Directory, Microsoft's directory of users and computers on a Windows network).
- **Service provider (SP)**: SAML's word for the application that receives the IdP's statement. OpenID Connect and NIST say **relying party (RP)**: it relies on someone else's check.
- **Assertion**: the IdP's signed statement, such as "this browser belongs to Ana, who logged in with MFA at 09:00". It is *asserted*: the app cannot check it except by trusting the signer.
- **Federation**: NIST SP 800-63C defines it as authenticating a subscriber to an RP without the RP directly verifying the subscriber's authenticators. The app never sees Ana's password or MFA.

**Animation: From thirty passwords to one trusted signer**
1. Without federation every app keeps its own password for Ana. Thirty login forms, thirty password stores, thirty accounts to find and delete when Ana leaves.
2. With federation Ana authenticates once, at the IdP, with the strongest MFA the company has. The apps never see the password.
3. The IdP issues a signed assertion for each app. Simplified: in SAML the browser carries it to the app, as lesson 4 shows step by step.
4. Each app was configured in advance with the IdP's identifier and its public signing key. That configuration is the trust: the app accepts what that key signs.
5. The flip side: whoever can make that key sign, or can talk an app into skipping the check, is whoever they like in every app at once.

**What "trust" means concretely.** Before the first login, an administrator connects the two sides. The SP stores the IdP's unique name (its *entity ID*, usually a URL), the IdP's login address and the IdP's signing certificate. The IdP stores the SP's entity ID and the address where the SP accepts assertions. NIST calls this a **pre-established trust agreement** and requires one at its two higher federation assurance levels.

Federation also works between organisations. The OASIS SAML technical overview's example is an airline and a car rental site: the airline's IdP vouches for its customer, and the car site gives that customer a session without a second password, because the two companies agreed in advance how to refer to the user.

```
# What a payroll app (the SP) stores about the company's IdP.
# Every field comes from the IdP's metadata (lesson 9).
idp:
  entity_id: https://idp.corp.example            # must equal the assertion's Issuer
  sso_url:   https://idp.corp.example/sso         # where to send users to log in
  signing_certificates:                           # public keys only
    - sha256: 41ab...                             # current key
sp:
  entity_id: https://payroll.example.com          # must appear in the Audience
  acs_url:   https://payroll.example.com/saml/acs # where assertions are accepted
  name_id_format: persistent                      # how users are identified
  want_assertions_signed: true
```
*A service provider's trust record, as YAML (a plain-text configuration format). Real products store the same fields under different names.*

**Three places a federation can fail**, and the lessons that cover each:

1. **At the IdP**: the signer itself is compromised, or an attacker adds a signer of their own. Every app trusts the result (lessons 13 and 14, Golden SAML).
2. **In transit and in the browser**: assertions and the session cookies they turn into are bearer credentials, so theft and replay work (lessons 5, 10 and 15, the Okta support case).
3. **At the SP**: the app's verification code checks the signature on one thing and then reads another (lessons 6 and 7, signature wrapping and the GitLab bypass).

Lessons 8 to 12 cover the alternative protocol (OpenID Connect), key management, sessions, provisioning and conditional access.

> **key:** Federation replaces many passwords with one trust decision per app: accept whatever this IdP's key signs, after checking it was meant for me, now. Every attack in this course breaks one of those three parts: the key, the checks, or the moment.

> **warn:** Misconception: SSO means one session. It means one *login*. After it, the IdP has a session and every app has its own, with its own cookie and lifetime. Disabling a user at the IdP does not end the app sessions already issued (lesson 10).

**Quiz:** A company moves 30 apps behind one IdP. Which statement is true?
A. MFA and offboarding now happen in one place, and that place becomes the most valuable account system to attack
B. The apps can now verify Ana's MFA themselves
C. Each app no longer needs a session of its own
D. Password phishing becomes impossible

*Answer:* A. MFA and offboarding now happen in one place, and that place becomes the most valuable account system to attack. Centralising login concentrates both benefit and risk: one place to enforce MFA and remove access, and one key that every app trusts. Apps still keep their own sessions, and the IdP's own login page can still be phished unless MFA is phishing-resistant.

**Quiz:** In federation, what does the service provider actually verify when Ana arrives?
A. Ana's password, forwarded by the IdP
B. That Ana's browser has an IdP cookie
C. A signed statement from the IdP, checked with the IdP's public key it stored in advance
D. Ana's MFA code, relayed by the browser

*Answer:* C. A signed statement from the IdP, checked with the IdP's public key it stored in advance. NIST's definition: the RP does not verify the subscriber's authenticators. It verifies the IdP's signed assertion with a key from the trust agreement, and the IdP's own cookie belongs to the IdP's domain, which the app cannot read.

## Lesson 2: XML Signature from zero: canonical form, digests and SignedInfo

SAML messages are **XML** (Extensible Markup Language, the W3C's text format of nested, named elements). A tiny example:

```
<Assertion ID="a1"><NameID>ana@corp.example</NameID></Assertion>
```

`Assertion` and `NameID` are **elements**, `ID="a1"` is an **attribute**. Real SAML also uses **namespaces**: a prefix like `saml:` or `ds:` stands for a URI, so `saml:Assertion` (from SAML) and `ds:Signature` (from XML Signature) can never clash with someone else's element of the same name. SAML signs messages with **XML Signature** (often written XML-DSig), a W3C standard. To read SAML attacks you need its two-step design, so this lesson builds it.

**Step zero: canonical form.** A digital signature is computed over bytes, but XML can say the same thing with different bytes: attributes in another order, single or double quotes, extra spaces inside a tag. A program that re-serialises the document on the way would break every signature.

The fix is **canonicalization** (C14N for short): a rule that turns any XML text into one standard byte form before hashing. SAML core (section 5.4.3) says implementations SHOULD use **Exclusive Canonicalization**, so that a signature over a SAML message can be verified independent of the XML document it is embedded in. The code uses Python's standard library, which implements C14N 2.0, a later W3C version; the idea is the same.

```
import base64, hashlib, xml.etree.ElementTree as ET

# Two serialisations of the same assertion: attribute order and quotes differ
a = '<Assertion ID="a1" Version="2.0"><NameID>ana@corp.example</NameID></Assertion>'
b = "<Assertion Version='2.0'  ID='a1'><NameID>ana@corp.example</NameID></Assertion>"

def digest(xml_text):
    canon = ET.canonicalize(xml_text)          # C14N 2.0: one canonical byte form
    return canon, base64.b64encode(hashlib.sha256(canon.encode()).digest()).decode()

for doc in (a, b):
    canon, d = digest(doc)
    print(canon)
    print("DigestValue:", d)

# Change one character of the content: the digest changes completely
print("DigestValue:", digest(a.replace("ana@", "bob@"))[1])

# Output:
# <Assertion ID="a1" Version="2.0"><NameID>ana@corp.example</NameID></Assertion>
# DigestValue: VLiOlftV5WiVF42v2udnVQ8wJuUbHrGCAfXy70n+5hI=
# <Assertion ID="a1" Version="2.0"><NameID>ana@corp.example</NameID></Assertion>
# DigestValue: VLiOlftV5WiVF42v2udnVQ8wJuUbHrGCAfXy70n+5hI=
# DigestValue: 1YHggAOci0w/b/t7vu/HS5Me6uCCiB4j33tsAao82Fg=
```
*Two byte strings with the same meaning canonicalise to identical text, so their SHA-256 digests (base64-encoded, as XML Signature stores them) match. One changed character gives an unrelated digest.*

**The signature's structure.** An XML Signature is a `Signature` element holding:

- `SignedInfo`, which names the canonicalization method, the signature algorithm, and one or more `Reference` elements. Each Reference has a `URI` such as `#a1` (meaning: the element whose ID is `a1`), a list of `Transforms`, a `DigestMethod` and a **`DigestValue`**: the hash of that element.
- `SignatureValue`: the signature over the canonical `SignedInfo`, made with the IdP's private key.
- optionally `KeyInfo`, which can carry a certificate.

The W3C names three placements: *enveloping* (the signature contains the data), *detached* (the data is elsewhere) and **enveloped** (the signature sits inside the element it signs). SAML core requires enveloped signatures and exactly one Reference pointing at the ID of the signed assertion or message. The *enveloped-signature transform* removes the Signature element before hashing, otherwise the signature would have to contain its own hash.

**Animation: What an enveloped signature covers**
1. A SAML response holding one assertion. The Signature element sits inside the Assertion it signs: an enveloped signature.
2. The Reference names the signed element only by its ID: URI=#a1 means the element with ID a1, wherever it is in the document.
3. Step 1 at the IdP: remove the Signature (enveloped transform), canonicalise the Assertion, hash it with SHA-256. The result goes into DigestValue.
4. Step 2 at the IdP: canonicalise SignedInfo, which contains the digest, and sign it with the private key. The assertion is protected through its digest.
5. The verifier repeats both steps: recompute the digest of the element with ID a1 and compare, then check SignatureValue over SignedInfo with the stored public key.
6. Neither step says where the element with ID a1 sits, or which element the application reads next. That gap is the whole of lessons 6 and 7.

The W3C specification calls these two steps **core validation**: *reference validation* (each DigestValue matches its referenced data) and *signature validation* (SignatureValue verifies over SignedInfo with the signer's key). The toy below builds both with Python's standard library. HMAC (from the cryptography course) stands in for the IdP's RSA key pair so the code runs anywhere; a real IdP signs with a private key and the SP checks with the public key.

```
# toysig.py: a toy XML Signature. HMAC-SHA256 stands in for the IdP's RSA
# key pair so it runs on the standard library; the structure is the real one.
import base64, copy, hashlib, hmac, xml.etree.ElementTree as ET
KEY = b"idp-key"

def b64(b): return base64.b64encode(b).decode()
def c14n(el): return ET.canonicalize(ET.tostring(el, encoding="unicode"))
def digest(el): return b64(hashlib.sha256(c14n(el).encode()).digest())

def without_sig(el):                    # the enveloped-signature transform
    el = copy.deepcopy(el)
    for s in el.findall("Signature"):
        el.remove(s)
    return el

def sign(a):                            # what the IdP does
    si = ET.Element("SignedInfo")
    ref = ET.SubElement(si, "Reference", URI="#" + a.get("ID"))
    ET.SubElement(ref, "DigestValue").text = digest(without_sig(a))
    sig = ET.SubElement(a, "Signature")
    sig.append(si)
    ET.SubElement(sig, "SignatureValue").text = b64(
        hmac.new(KEY, c14n(si).encode(), "sha256").digest())

def check(sig, el):                     # core validation, two steps
    si = sig.find("SignedInfo")
    ok_ref = hmac.compare_digest(si.find("Reference/DigestValue").text,
                                 digest(without_sig(el)))
    ok_sig = hmac.compare_digest(sig.find("SignatureValue").text, b64(
        hmac.new(KEY, c14n(si).encode(), "sha256").digest()))
    return ok_ref and ok_sig
```
*toysig.py, reused in later lessons. sign() fills DigestValue, then SignatureValue; check() repeats both computations on the element it is handed.*

```
import xml.etree.ElementTree as ET
from toysig import sign, check

a = ET.fromstring('<Assertion ID="a1"><NameID>ana@corp.example</NameID></Assertion>')
sign(a)
sig = a.find("Signature")
print("DigestValue:", sig.find("SignedInfo/Reference/DigestValue").text)
print("valid as issued:", check(sig, a))

a.find("NameID").text = "admin@corp.example"      # tamper with the content
print("valid after edit:", check(sig, a))

# Output:
# DigestValue: FO0rXwp+CWegYRj1dqaPmpacW4cJUeE2Zu2aTSSBnmo=
# valid as issued: True
# valid after edit: False
```
*Editing the signed content changes its digest, so reference validation fails.*

**Predict:** An attacker changes the NameID inside a signed assertion and also replaces the DigestValue with the hash of the edited assertion. Does the signature still verify?

*Answer:* No. The DigestValue lives inside SignedInfo, and SignedInfo is what the private key signed. Changing the digest changes SignedInfo, so SignatureValue no longer verifies, and the attacker cannot re-sign without the IdP's key.

That is why real attacks on XML signatures leave the cryptography alone. They attack the *bookkeeping around it*: which element the digest was computed over, which DigestValue the verifier read, which assertion the application used. Lesson 7 shows a library that read a DigestValue from the wrong place.

> **key:** The W3C specification's security section says it in two lines: *only what is signed is secure*, and applications should *see what is signed*, meaning they must act on the exact data that was hashed and verified, not on some other view of the document.

**Quiz:** Why does SAML canonicalise the assertion before hashing it?
A. To encrypt the assertion
B. So that harmless re-serialisation (attribute order, quotes, spacing) does not change the bytes that are hashed
C. To remove attributes the SP does not need
D. To make the assertion smaller for the URL

*Answer:* B. So that harmless re-serialisation (attribute order, quotes, spacing) does not change the bytes that are hashed. Canonicalization maps every equivalent serialisation to one byte form, so a proxy or library that rewrites whitespace or attribute order does not break the signature. It neither encrypts nor shrinks anything.

**Quiz:** In an enveloped XML signature, what does SignatureValue directly sign?
A. The whole SAML response
B. Only the NameID
C. The certificate in KeyInfo
D. The canonical SignedInfo element, which contains the digest of the referenced element

*Answer:* D. The canonical SignedInfo element, which contains the digest of the referenced element. SignatureValue covers SignedInfo. The referenced element is protected indirectly, through the DigestValue inside SignedInfo. KeyInfo is not covered unless a Reference points at it, which is one reason a verifier must not trust a key just because the message carries it.

## Lesson 3: Inside a SAML response: Issuer, Subject, Conditions and statements

**SAML** (Security Assertion Markup Language: an XML-based language for making security *assertions*) was developed by the Security Services Technical Committee (SSTC) of **OASIS** (the Organization for the Advancement of Structured Information Standards). SAML 2.0, the version in use today, was published in March 2005 as a set of documents: *core* (assertions and protocol messages), *bindings* (how messages ride on HTTP), *profiles* (rules for a use case such as web SSO), *metadata* (how parties describe themselves) and others.

Here is the message an IdP sends back after Ana logs in, decoded from base64 and shortened (the dots replace long standard URIs). The next blocks walk through it part by part.

```
<samlp:Response ID="r-12" InResponseTo="id-7f3a" Version="2.0"
    IssueInstant="2026-11-13T09:00:05Z"
    Destination="https://app.example.com/saml/acs">
  <saml:Issuer>https://idp.corp.example</saml:Issuer>
  <samlp:Status><samlp:StatusCode Value="...:status:Success"/></samlp:Status>
  <saml:Assertion ID="as-91" Version="2.0" IssueInstant="2026-11-13T09:00:05Z">
    <saml:Issuer>https://idp.corp.example</saml:Issuer>
    <ds:Signature>...Reference URI="#as-91"...</ds:Signature>
    <saml:Subject>
      <saml:NameID Format="...:nameid-format:persistent">u-5c1e9</saml:NameID>
      <saml:SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
        <saml:SubjectConfirmationData InResponseTo="id-7f3a"
            Recipient="https://app.example.com/saml/acs"
            NotOnOrAfter="2026-11-13T09:05:05Z"/>
      </saml:SubjectConfirmation>
    </saml:Subject>
    <saml:Conditions NotBefore="2026-11-13T09:00:00Z"
                     NotOnOrAfter="2026-11-13T09:05:05Z">
      <saml:AudienceRestriction>
        <saml:Audience>https://app.example.com</saml:Audience>
      </saml:AudienceRestriction>
    </saml:Conditions>
    <saml:AuthnStatement AuthnInstant="2026-11-13T09:00:01Z" SessionIndex="s-77"
        SessionNotOnOrAfter="2026-11-13T17:00:01Z"/>
    <saml:AttributeStatement>
      <saml:Attribute Name="groups"><saml:AttributeValue>finance</saml:AttributeValue>
      </saml:Attribute>
    </saml:AttributeStatement>
  </saml:Assertion>
</samlp:Response>
```
*A SAML response with one signed assertion (illustrative values; later lessons reuse these IDs). Times are UTC.*

**The envelope.** `Response` is the *protocol message*. Its `InResponseTo` names the request the SP sent (lesson 4), `Destination` is the SP endpoint it was meant for, and `Status` says whether login succeeded. The SAML web SSO profile says an error response MUST NOT contain any assertion.

**The assertion** is the IdP's statement. `Issuer` is the IdP's entity ID: who is speaking. The `Signature` references the assertion's own ID, `as-91`. An IdP can also send it as an `EncryptedAssertion` (W3C XML Encryption, with the SP's public key from its metadata), so the browser and anything recording it cannot read the attributes; the SP decrypts it, then runs every check below.

**Subject** says who the statement is about. `NameID` identifies the user, in a *format*: `persistent` (in SAML core: an opaque pseudo-random value specific to one IdP and SP pair, so different apps cannot correlate the user), `transient` (a one-time value) or `emailAddress`, among others.

**SubjectConfirmation** says how the SP should check that the presenter is that subject. Method `bearer` means whoever bears (presents) the assertion is accepted, exactly like the bearer tokens of the OAuth course. To limit a bearer credential, the profile requires `SubjectConfirmationData` with a **`Recipient`** (the SP's address), a **`NotOnOrAfter`** deadline for delivering it, and `InResponseTo` when the login began with a request.

**Conditions** bound validity: `NotBefore` and `NotOnOrAfter` give a time window, and **`AudienceRestriction`** lists the SPs this assertion is for, like a JWT's `aud`. The profile makes an Audience naming the SP mandatory.

**Statements** carry the facts. `AuthnStatement` records when the user authenticated (`AuthnInstant`), a `SessionIndex` naming the IdP session, and optionally `SessionNotOnOrAfter`, when the SP should end its session. `AttributeStatement` carries attributes such as email, groups or roles, which many SPs turn straight into permissions.

**Animation: Five parts under one signature**
1. One assertion, five parts, one signature that covers them all.
2. Issuer: the IdP's entity ID. The SP must check it is the IdP it trusts, and that the key which verified the signature belongs to that IdP.
3. Subject: NameID u-5c1e9, delivered by bearer. Recipient and NotOnOrAfter limit where and until when a stolen copy could be presented.
4. Conditions: valid 09:00:00 to 09:05:05 and only for https://app.example.com. Another SP must refuse it, even though the signature is genuine.
5. AuthnStatement: Ana authenticated at 09:00:01, IdP session s-77. The app may use this to demand a fresh login for sensitive actions.
6. AttributeStatement: groups = finance. If the app maps this to a role, whoever can mint assertions decides roles. Hold that thought until Golden SAML.

**Which identifier to key accounts on.** It is tempting to use the email address as NameID because it is readable. NIST SP 800-63C says federated identifiers SHOULD NOT contain plaintext personal information such as usernames or email addresses at its lowest level (FAL1, federation assurance level 1), and SHALL NOT at FAL2 and above. Email addresses also change hands. The safer pattern is the one the OAuth course gave for OIDC: key the local account on the pair (Issuer, persistent NameID), the SAML twin of (iss, sub).

> **warn:** Attributes are authorization input. An SP that maps `groups=admins` in the assertion to admin rights hands role decisions to whoever controls assertion content: the IdP's administrators, anyone who compromises them, and anyone who can get an unsigned assertion past the SP.

> **tip:** To read a real response from your own test login, copy the SAMLResponse form field and base64-decode it. Browser extensions and Burp Suite (PortSwigger's web testing proxy) decode it for you. Treat captured responses as credentials until they expire.

**Quiz:** An assertion for `https://payroll.example.com` is presented, within its time window and with a valid signature, to `https://wiki.example.com`. What should the wiki do?
A. Accept it, since the IdP signed it
B. Accept it but log a warning
C. Reject it: its AudienceRestriction does not name the wiki
D. Forward it to the payroll app

*Answer:* C. Reject it: its AudienceRestriction does not name the wiki. The Audience says which SP the IdP meant the statement for. A genuine signature only proves who issued it. Accepting another SP's assertion would let any app that receives assertions log in as its users elsewhere.

**Quiz:** Why does a bearer SubjectConfirmation carry a Recipient and a NotOnOrAfter?
A. They limit where and until when a copied assertion can be presented, because bearer means whoever holds it is accepted
B. They tell the IdP where to send logout messages
C. They encrypt the NameID
D. They are optional decoration

*Answer:* A. They limit where and until when a copied assertion can be presented, because bearer means whoever holds it is accepted. Bearer credentials need limits on replay. Recipient pins the delivery address (the SP's assertion consumer service URL) and NotOnOrAfter caps how long a captured copy works. The profile makes both required.

## Lesson 4: SAML web SSO step by step: AuthnRequest, bindings and RelayState

A **profile** in SAML is a recipe for one use case, and the one that matters here is **Web Browser SSO**. A **binding** says how a SAML message rides on a lower protocol. Web SSO uses three:

- **HTTP Redirect**: the message goes in a URL query parameter, compressed with DEFLATE (a standard lossless compression format, RFC 1951) and base64-encoded, delivered by a 302 or 303 redirect.
- **HTTP POST**: the message is base64-encoded into a hidden field of an HTML form that script submits automatically.
- **HTTP Artifact**: the browser carries only a short reference (an *artifact*), and the SP fetches the real message from the IdP over a direct server-to-server call.

The SP's endpoint that receives responses is the **Assertion Consumer Service** (ACS): the service that consumes assertions.

**Animation: SP-initiated SSO: Redirect out, POST back**
1. Ana opens /reports at the app with no session. The app saves where Ana was going and builds an AuthnRequest with a fresh ID (id-7f3a).
2. The browser follows the redirect to the IdP. The request rides in the URL, compressed and encoded (Redirect binding).
3. The IdP authenticates Ana (password and MFA), creates its own session, builds a signed Response with InResponseTo=id-7f3a, and returns an auto-submitting form.
4. Script posts the form to the app's ACS URL (POST binding), with RelayState returned unchanged. The app now runs every check of lesson 5.
5. Valid: the app creates its own session cookie and sends Ana to /reports. The assertion's job is done; from here on the app session is the credential.
6. Ten minutes later Ana opens payroll. The IdP still has a session, so steps 3 and 4 happen without a password prompt. That is the single sign-on.

```
import base64, zlib
from urllib.parse import quote, unquote

def encode_redirect(xml: str) -> str:
    raw = zlib.compressobj(9, zlib.DEFLATED, -15)      # raw DEFLATE, no zlib header
    data = raw.compress(xml.encode()) + raw.flush()
    return quote(base64.b64encode(data).decode(), safe="")

def decode_redirect(param: str) -> str:
    return zlib.decompress(base64.b64decode(unquote(param)), -15).decode()

req = ('<samlp:AuthnRequest xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol" '
       'xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion" ID="id-7f3a" Version="2.0" '
       'IssueInstant="2026-11-13T09:00:00Z" '
       'AssertionConsumerServiceURL="https://app.example.com/saml/acs">'
       '<saml:Issuer>https://app.example.com</saml:Issuer></samlp:AuthnRequest>')

param = encode_redirect(req)
print(len(req), "bytes of XML became", len(param), "URL characters")
print("https://idp.corp.example/sso?SAMLRequest=" + param[:40] + "...&RelayState=r81c")
print(decode_redirect(param) == req)

# Output:
# 319 bytes of XML became 276 URL characters
# https://idp.corp.example/sso?SAMLRequest=fVBLa8MwDP4rQffETgstE0kgrJdCe2m3HXYznkYD...&RelayState=r81c
# True
```
*How the Redirect binding packs an AuthnRequest into a URL, and how anyone (including a defender reading proxy logs) unpacks it. Raw DEFLATE means no zlib header (window bits -15).*

**RelayState** is the SP's own state token. The IdP must return it unchanged. The SAML technical overview's example uses it to remember the page Ana originally asked for. If an SP puts a URL there and redirects to it after login, it must check that URL against an allowlist, as the OWASP SAML Security Cheat Sheet (OWASP: the Open Worldwide Application Security Project) recommends; otherwise RelayState is an open redirect.

**IdP-initiated SSO** starts at the IdP instead: Ana clicks an app tile on the IdP's portal, and the IdP posts an *unsolicited* response with no InResponseTo. The profile allows it. OWASP calls it inherently less secure because the SP cannot tell whether the user meant to log in, the same *login CSRF* problem the OAuth course solved with state: an attacker could log a victim into the attacker's own account. NIST SP 800-63C requires RP-initiated federation at FAL2 and above.

**Front channel versus back channel.** In the POST binding the assertion passes through the browser (the *front channel*), so anything in the browser (an extension, malware, a support recording) can copy it. With the Artifact binding, or OIDC's authorization code flow, the browser carries only a short-lived reference and the SP collects the real assertion directly from the IdP (the *back channel*). NIST recommends back-channel presentation at FAL2 and above. It requires the reference to be single-use, usable by one RP only and time-limited, and says it SHOULD expire within five minutes.

> **tip:** Defender view. At the IdP, log every assertion issued: user, SP, time, authentication methods, assertion ID. At the SP, log every AuthnRequest ID created, every response received with its InResponseTo, assertion ID, Issuer, NameID and source IP, and every rejection with its reason. Lesson 14 shows why the join between those two logs is the best detector of forged assertions.

**Quiz:** Why does the SP put a fresh ID in its AuthnRequest and expect it back as InResponseTo?
A. To choose which signing key the IdP uses
B. To compress the request
C. Because the Redirect binding requires a numeric ID
D. To tie the response to a login this browser actually started, blocking unsolicited and injected responses

*Answer:* D. To tie the response to a login this browser actually started, blocking unsolicited and injected responses. InResponseTo binds the response to a request the SP issued in this session, the SAML counterpart of OAuth's state and OIDC's nonce. An SP that ignores it accepts responses it never asked for.

**Quiz:** A security review finds an SP that redirects to whatever URL arrives in RelayState after login. What is the risk?
A. None: RelayState is signed by the IdP
B. An open redirect: attackers can send users through a real login and then on to a phishing page
C. The assertion will expire
D. The IdP will refuse to log the user in

*Answer:* B. An open redirect: attackers can send users through a real login and then on to a phishing page. RelayState is not covered by the assertion's signature and returns through the browser. OWASP's advice is to validate it against an allowlist when it carries a URL.

## Lesson 5: Validating a SAML response: every check, and the replay cache

A valid signature proves one thing: the IdP's key signed these bytes. It does not prove the assertion was meant for this app, for this login, or for now. The SAML web SSO profile (section 4.1.4.3) lists what the SP MUST verify, and the JWT validation lesson of the OAuth course had the same shape: signature first, then every claim.

Here is the full list for one response, in the order a careful SP applies it.

1. **Parse safely**: reject documents with a DTD (document type definition, which declares entities); external entities can make a parser read files or URLs ([OWASP XXE Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html)).
2. **Validate against the SAML schemas**, using local trusted copies (OWASP).
3. **Find exactly one assertion at the expected absolute path** (Response, then Assertion); lessons 6 and 7 show why.
4. **Require a signature** and verify it with the key stored for this IdP, never a certificate from the message's own KeyInfo.
5. **Check the signature references this assertion** (or the Response containing it).
6. **Issuer** is the expected IdP; **Destination** and **Recipient** are your ACS URL.
7. **InResponseTo** matches a request this session sent (unless you deliberately allow IdP-initiated login).
8. **Time**: now is inside NotBefore and NotOnOrAfter, with a small clock-skew allowance.
9. **Audience** names your entity ID.
10. **Replay**: this assertion ID was never accepted before.

```
SP_ID, ACS = "https://app.example.com", "https://app.example.com/saml/acs"
IDP_ID, SKEW = "https://idp.corp.example", 60   # 60 s of clock skew allowed
pending = {"id-7f3a"}       # AuthnRequest IDs this session sent
seen = {}                   # assertion ID maps to its NotOnOrAfter (replay cache)

def validate(a, now):       # a: fields of an already signature-checked assertion
    if a["issuer"] != IDP_ID:                     return "wrong issuer"
    if SP_ID not in a["audiences"]:               return "not for this SP"
    if a["recipient"] != ACS:                     return "wrong recipient"
    if a["id"] in seen:                           return "replay"
    if a["in_response_to"] not in pending:        return "unsolicited or stale"
    if now + SKEW < a["not_before"]:              return "not yet valid"
    if now - SKEW >= a["not_on_or_after"]:        return "expired"
    seen[a["id"]] = a["not_on_or_after"]          # keep until it would expire
    pending.discard(a["in_response_to"])
    return "ok: session for " + a["name_id"]

a = {"id": "as-91", "issuer": IDP_ID, "audiences": [SP_ID], "recipient": ACS,
     "in_response_to": "id-7f3a", "not_before": 1000, "not_on_or_after": 1300,
     "name_id": "u-5c1e9"}
print(validate(a, now=1010))
print(validate(a, now=1020))                  # same response posted again
print(validate(dict(a, id="as-92", audiences=["https://other.example"]), now=1030))
print(validate(dict(a, id="as-93"), now=1400))  # late; its request is used up

# Output:
# ok: session for u-5c1e9
# replay
# not for this SP
# unsolicited or stale
```
*Checks 6 to 10 on the fields of an assertion whose signature already verified. Times are seconds; 1000 stands for 09:00:00. Simplified: real assertions carry NotOnOrAfter in both Conditions and SubjectConfirmationData, and both are checked.*

**Animation: Four responses through the checklist**
1. Call 1: assertion as-91 arrives at now=1010, in reply to request id-7f3a that this session sent.
2. Issuer, Audience and Recipient match this SP's configuration.
3. Not seen before, and its InResponseTo is a request still pending in this session.
4. Inside the window: 1010 is after NotBefore 1000 and before NotOnOrAfter 1300 (60 seconds of skew allowed either side).
5. Accepted. The ID goes into the replay cache until 1300, and the request is used up.
6. Call 2: the same response is posted again ten seconds later, say from a copy in a proxy log. Same signature, same everything: the cache stops it.
7. Call 3: a genuine, signed assertion addressed to another SP. Valid signature, wrong audience.
8. Call 4: a new assertion ID, but its request was already answered, and it is late anyway. The first failing check reports.

**The replay cache.** The profile says that with the POST binding the SP MUST keep the IDs of accepted assertions for as long as they would be valid under their NotOnOrAfter. That bound keeps the cache small: an entry can be dropped once the assertion would be rejected as expired anyway. When the SP runs on several servers, the cache must be shared between them, or an attacker simply replays to a different server.

**Clock skew.** The IdP and SP clocks never agree exactly. Allow a small skew (a minute or two), not hours: CISA's advisory on the SolarWinds intrusions (a 2020 espionage campaign that began with a backdoored update to SolarWinds' Orion network monitoring software; lesson 13) notes that most organisations' SAML tokens are valid for an hour and that a 24-hour validity could be unusual, so very long windows are themselves a signal (lesson 14).

> **warn:** Do not write this yourself for production. Use a maintained SAML library, configure it strictly (signed assertions required, exact Audience and ACS URL, no IdP-initiated login unless needed) and patch it quickly: lesson 7 is about a widely used library that had a critical flaw in step 5. The toy here exists to make each check visible.

> **tip:** Defender view: log every rejection with its reason, assertion ID, Issuer, NameID and source IP. Signature failures and digest mismatches from one address are someone probing the verifier; replays of an accepted ID are a stolen assertion; audience failures can be a misconfigured new app or a token from another SP being reused.

**Quiz:** An SP checks the signature, Issuer and time window, but not the Audience. Which attack does that allow?
A. A malicious or compromised SP that receives the user's assertions can replay them to this SP and log in as those users
B. None, the signature is enough
C. XML signature wrapping
D. Login CSRF only

*Answer:* A. A malicious or compromised SP that receives the user's assertions can replay them to this SP and log in as those users. Every SP that federates with the same IdP receives genuine, signed assertions about its users. Without the Audience check, any of them (or anyone who breaches one) can present those assertions here. It is the SAML twin of accepting a JWT with someone else's aud.

**Quiz:** The SP runs on three servers behind a load balancer, each with its own in-memory replay cache. What is the weakness?
A. None
B. The caches will overflow
C. An attacker can replay a captured assertion to a server that has not seen it yet
D. The IdP cannot sign for three servers

*Answer:* C. An attacker can replay a captured assertion to a server that has not seen it yet. A replay cache only works if every server that can accept the assertion consults it. Use a shared store with entries that expire at the assertion's NotOnOrAfter.

## Lesson 6: XML signature wrapping: the verifier and the app read different parts

An analogy first. A notary stamps page 3 of a contract. Someone staples a new, unstamped page 1 on top. The clerk checks that the stamp on page 3 is genuine, then reads the terms on page 1. Every individual check passed; the two checks were about different pages.

**XML Signature Wrapping** (XSW) is that bug in software. In 2012 Juraj Somorovsky and colleagues, mostly at Ruhr University Bochum in Germany, published *On Breaking SAML: Be Whoever You Want to Be* at the USENIX Security Symposium (a major academic security conference). They analysed 14 major SAML frameworks and found 11 vulnerable to XSW, including Salesforce, Shibboleth (open-source SSO software built on the OpenSAML library) and IBM's XS40 Security Gateway appliance. They reported every issue to the vendors' security teams and in many cases worked with them on the patches.

The paper's model explains why the bug is so common. An SP's processing splits into two parts, which the authors found separated in all frameworks: the **signature verifier**, which follows the Reference to the element with the right ID and checks digest and signature, then returns *true*; and the **claims processor**, which then searches the document for an Assertion and reads the user from it.

If those two parts locate "the assertion" differently, an attacker who holds any validly signed response (for example a genuine login as a low-privilege user) can rearrange the document: move the signed assertion somewhere the verifier still finds it by ID, and put a new, unsigned assertion where the claims processor looks. The signature still verifies, because the signed element was never changed, only moved.

**Animation: Wrapping: the signed assertion moves, an unsigned one takes its place**
1. Genuine response: Mallory, a real low-privilege user, logged in and received a signed assertion a1. Mallory now holds a validly signed document.
2. Mallory moves assertion a1, untouched and still signed, into an extension element the schema allows. Its digest is unchanged because its content is unchanged.
3. Mallory inserts a new assertion x9 naming an administrator, unsigned, in the position where an Assertion normally sits.
4. The verifier follows Reference #a1, finds a1 wherever it is, recomputes the digest, checks the signature: valid. It returns true.
5. The app looks for the first Assertion in the document and finds x9. It logs Mallory in as the administrator.
6. Fixed: the verifier hands the app the element it verified, and rejects any document with more than one Assertion or a duplicate ID. x9 is never read.

```
import xml.etree.ElementTree as ET
from toysig import sign, check

def login_vulnerable(resp):
    sig = resp.find(".//Signature")
    ref = sig.find("SignedInfo/Reference").get("URI")[1:]
    signed = next(e for e in resp.iter() if e.get("ID") == ref)  # found by ID, anywhere
    if not check(sig, signed):
        return "rejected"
    return resp.find(".//Assertion/NameID").text      # but reads the FIRST assertion

def login_fixed(resp):
    found = resp.findall("Assertion")                  # absolute: Response/Assertion
    if len(found) != 1 or len(resp.findall(".//Assertion")) != 1:
        return "rejected: expected exactly one assertion"
    a = found[0]
    sig = a.find("Signature")                          # its own enveloped signature
    if sig is None or sig.find("SignedInfo/Reference").get("URI") != "#" + a.get("ID"):
        return "rejected: assertion does not sign itself"
    if not check(sig, a):
        return "rejected: bad signature"
    return a.find("NameID").text                       # use only what was verified
```
*Vulnerable and fixed SP logic, using toysig.py from lesson 2. The vulnerable version verifies one element and reads another; the fixed one reads only what it verified.*

```
# The IdP issues a genuine response for Mallory, a real but low-privilege user
good = ET.fromstring('<Response><Assertion ID="a1"><NameID>mallory@corp.example'
                     '</NameID></Assertion></Response>')
sign(good.find("Assertion"))
print("genuine:", login_vulnerable(good), "|", login_fixed(good))

# Wrapped copy: the signed assertion moved into an extension element,
# an unsigned assertion with another ID placed first
signed_a = good.find("Assertion")
wrapped = ET.fromstring('<Response><Assertion ID="x9"><NameID>admin@corp.example'
                        '</NameID></Assertion><Extensions/></Response>')
wrapped.find("Extensions").append(signed_a)
print("wrapped:", login_vulnerable(wrapped), "|", login_fixed(wrapped))

# Output:
# genuine: mallory@corp.example | mallory@corp.example
# wrapped: admin@corp.example | rejected: expected exactly one assertion
```
*Continued. A toy, not a working attack on any real library: real frameworks needed different wrapper positions, which is what the paper catalogued.*

**Variants the paper found.** *Signature exclusion*: in 3 of the 14 frameworks, the verifier simply skipped validation when no Signature element was present. *Untrusted keys*: a verifier that takes the key from the message's own KeyInfo lets an attacker sign with any key. *Duplicate IDs*: some frameworks checked that the processed assertion's ID matched the Reference, which fails when two elements share that ID.

**Countermeasures, from the paper.** *Only process what is hashed*: the verifier passes on only the signed parts. *Mark signed elements*: the verifier tags what it verified and the claims processor uses only tagged elements. The paper found SimpleSAMLphp (a PHP SAML library) resistant to all its tests: it validates the schema, extracts each assertion into its own tree, checks that each signature references its own assertion, verifies on that tree, and processes only those trees. The OWASP SAML cheat sheet adds: never select security elements with `getElementsByTagName` (a whole-document search by name), use absolute paths, and take keys only from your own trust store.

**A sibling bug, 2018.** CERT/CC note VU#475445 (CERT/CC: the CERT Coordination Center at Carnegie Mellon University, which coordinates disclosure) described multiple SAML libraries that used XML canonicalization and DOM text APIs inconsistently around comments. The signature was checked over canonical text, where a comment inside a NameID makes no difference, but the library's text lookup returned only the text before the comment. So text could be cut out of what the app read without touching what was signed. Affected libraries, including ruby-saml and python-saml from OneLogin (an identity provider company), released fixes; Kelby Ludwig of Duo Security (an MFA vendor), who found it, published the details.

The common root: two components parse the same bytes and disagree about what they say.

> **key:** One parse, one element. The code that verifies the signature must hand the verified element to the code that makes decisions, and nothing else in the document may be consulted. Any second search of the document, by name, by position or by a second parser, reopens the gap.

> **tip:** Defender view. Signature wrapping leaves a valid signature, so watch structure and correlation: responses with more than one Assertion, duplicate ID attributes, elements in unusual places, and SP logins for users the IdP never issued an assertion to at that time. SAML Raider, a Burp Suite extension originally written by Roland Bischofberger and Emanuel Duss at HSR (a Swiss technical university), includes XSW tests for checking your own SPs in a lab.

**Quiz:** In the wrapped document, why does the digest check still pass?
A. The attacker recomputed the DigestValue
B. The signed assertion was moved but not changed, and the verifier finds it by ID wherever it is
C. XML Signature does not hash assertions
D. The attacker used the IdP's key

*Answer:* B. The signed assertion was moved but not changed, and the verifier finds it by ID wherever it is. Reference validation hashes the element with the referenced ID. Moving an element does not change its canonical bytes, so the digest matches; the flaw is that the application then reads a different element.

**Quiz:** Which fix closes the class of bug rather than one variant?
A. Reject responses whose first Assertion has no Signature child
B. Blocklist the Extensions element
C. Use a longer RSA key
D. Have the verifier return the exact element it verified, and make the app use only that element

*Answer:* D. Have the verifier return the exact element it verified, and make the app use only that element. Blocking one wrapper position or element name leaves others: the paper found a new variant against Salesforce despite specific countermeasures. Binding the decision to the verified element (only process what is hashed) removes the gap itself. Key length is irrelevant: the crypto was never broken.

## Lesson 7: Case: ruby-saml CVE-2024-45409 and the GitLab SAML bypass (2024)

**ruby-saml** is the Ruby library for the service provider side of SAML (its own description: for implementing the client side of a SAML authorization), and **omniauth-saml** builds on it. GitLab, the code hosting and DevOps platform, uses both for its SAML login.

On 10 September 2024 the maintainers published GitHub security advisory (GHSA) GHSA-jw9c-mfg7-9rx2, **CVE-2024-45409**, titled *SAML authentication bypass via Incorrect XPath selector*. In its words, ruby-saml did not properly verify the signature of the SAML Response, and an unauthenticated attacker with access to any signed SAML document from the IdP could forge a Response or Assertion with arbitrary contents and log in as any user. Affected: versions up to 1.12.2 and 1.13.0 to 1.16.0; fixed in 1.12.3 and 1.17.0. It was reported by ahacker1 of SecureSAML, and GitHub, which assigned the CVE, scored it 10.0, the maximum, under CVSS 3.1 (the advisory page now shows 9.9 under the newer CVSS 4.0).

**The root cause is one character.** XPath is the query language for picking nodes out of an XML tree. A path starting with `./` searches below the current node; a path starting with `//` searches the **whole document from its root**, whatever node you start from. The library verified SignatureValue over the genuine SignedInfo, then fetched the DigestValue to compare with the assertion's hash using `//ds:DigestValue` "from" the Reference, which really meant: the first DigestValue anywhere in the document.

A write-up by ProjectDiscovery (the company behind the Nuclei scanner) explains the consequence: an extra DigestValue placed earlier in the document, inside the response's `samlp:Extensions` element (which accepts arbitrary namespaced content), is the one the library compared. So the assertion's content could change while the signature check still passed over the untouched SignedInfo. It is lesson 6's lesson again: the signature step and the digest step looked at different parts.

```
# lib/xml_security.rb, validate_signature (ruby-saml), simplified
# ref is the Reference element inside SignedInfo.

# Vulnerable (up to 1.12.2 and 1.13.0 to 1.16.0):
ref = REXML::XPath.first(sig_element, "//ds:Reference", {"ds"=>DSIG})
encoded_digest_value = REXML::XPath.first(ref, "//ds:DigestValue", {"ds"=>DSIG})

# Fixed (1.12.3; 1.17.0 differs only in the error text), September 2024:
signed_info_element = REXML::XPath.first(sig_element, "./ds:SignedInfo", {"ds"=>DSIG})
ref = REXML::XPath.first(signed_info_element, "./ds:Reference", {"ds"=>DSIG})
reference_nodes = document.xpath("//*[@ID=$id]", nil, { 'id' => extract_signed_element_id })
if reference_nodes.length > 1   # no two elements may share the signed ID
  return append_error("Duplicated IDs found", soft)
end
encoded_digest_value = REXML::XPath.first(ref, "./ds:DigestValue", {"ds"=>DSIG})
```
*The essential lines of the fix commit (shortened). Every lookup now stays inside SignedInfo with ./ paths, and documents with two elements carrying the signed ID are rejected.*

```
require "rexml/document"
DS = { "ds" => "http://www.w3.org/2000/09/xmldsig#" }

xml = <<~XML
  <Response xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
    <Extensions><ds:DigestValue>PLANTED</ds:DigestValue></Extensions>
    <Assertion ID="a1">
      <ds:Signature><ds:SignedInfo><ds:Reference URI="#a1">
        <ds:DigestValue>GENUINE</ds:DigestValue>
      </ds:Reference></ds:SignedInfo></ds:Signature>
    </Assertion>
  </Response>
XML

doc = REXML::Document.new(xml)
ref = REXML::XPath.first(doc, "//ds:Reference", DS)

# Vulnerable (ruby-saml up to 1.12.2 and 1.13.0 to 1.16.0): "//" starts at the root
puts REXML::XPath.first(ref, "//ds:DigestValue", DS).text
# Fixed: "./" stays inside this Reference
puts REXML::XPath.first(ref, "./ds:DigestValue", DS).text

# Output:
# PLANTED
# GENUINE
```
*The XPath behaviour on a tiny document, run with REXML, the XML library that ships with Ruby. Same starting node, two different answers.*

**Animation: Which DigestValue does the query return?**
1. The document: a genuine signed structure under the Assertion, plus an extra DigestValue inside Extensions, earlier in document order.
2. Signature step: SignatureValue is checked over the genuine SignedInfo. It passes, because SignedInfo was not touched.
3. Digest step, vulnerable: //ds:DigestValue restarts at the root and returns the first match in document order, the planted one.
4. The library compares the hash of the (modified) assertion with the planted value. They match, so the forged content is accepted.
5. Fixed: ./ds:DigestValue stays under this Reference and returns the genuine value, which no longer matches a modified assertion.

**GitLab's response.** On 17 September 2024 GitLab released critical patch versions 17.3.3, 17.2.7, 17.1.8, 17.0.8 and 16.11.10, updating omniauth-saml to 2.2.1 and ruby-saml to 1.17.0; GitLab.com was already patched, and only instances with SAML login configured were affected. Its interim mitigation for self-managed instances is the instructive part: turn on **GitLab's own two-factor authentication** for every account and disallow the SAML two-factor bypass option. GitLab noted explicitly that **enabling MFA at the identity provider does not mitigate** the flaw. The attacker never visits the IdP: the forged response goes straight to GitLab.

**Detection, from GitLab's advisory.** Failed attempts tend to leave `RubySaml::ValidationError` entries in the `application_json` log (for example a callback URL mismatch or a fingerprint mismatch). A successful forgery logs in with whatever external identity (`extern_uid`) the attacker chose, so GitLab suggested hunting for unusual extern_uid values, SAML responses in `auth_json` with missing or wrong attributes, and published two Sigma rules (Sigma is a vendor-neutral format for detection rules): a user with more than one extern_uid over time, and a GitLab SAML login from an IP address different from the user's IdP sign-ins.

**A sequel.** On 12 March 2025 Peter Stöckli of GitHub Security Lab described CVE-2025-25291 and CVE-2025-25292, found by GitHub and by ahacker1: ruby-saml read the signature with two XML parsers (REXML and Nokogiri), and documents could be built that each parser read differently. Fixed in 1.18.0. GitHub's conclusion: the deeper problem was the disconnect between verifying the hash and verifying the signature.

> **key:** MFA at the IdP protects the IdP's login. It does nothing for an SP whose verification code can be fooled, because the attacker skips the IdP entirely. Patch SAML libraries as fast as you patch internet-facing servers, and correlate SP logins with IdP sign-ins.

**Quiz:** Why did enabling MFA at the IdP not protect GitLab instances from CVE-2024-45409?
A. The IdP's MFA was too weak
B. GitLab ignores IdP MFA by design
C. The forged response was presented directly to GitLab; the IdP was never asked to authenticate anyone
D. The flaw was in the IdP

*Answer:* C. The forged response was presented directly to GitLab; the IdP was never asked to authenticate anyone. An SP-side verification bypass means the attacker constructs the response and posts it to the SP. Controls that live at the IdP never run. GitLab's mitigation was a second factor at GitLab itself.

**Quiz:** A ruby-saml lookup used `//ds:DigestValue` starting from the Reference element. What does that query return?
A. The first DigestValue anywhere in the document, in document order
B. The DigestValue child of that Reference
C. All DigestValues, which the library then compares
D. Nothing, because // is invalid XPath

*Answer:* A. The first DigestValue anywhere in the document, in document order. In XPath, // at the start of a path means descendant-or-self from the document root, whatever the context node. ./ds:DigestValue restricts the search to children of the current node, which is what the fix uses.

## Lesson 8: OIDC as the modern alternative: the same job in JSON

The API, OAuth and JWT course built **OpenID Connect** (OIDC): an identity layer on OAuth 2.0 in which the IdP (the *OpenID Provider*) returns a signed **ID token** to the app (the *relying party*). The OpenID Foundation published OIDC Core 1.0 as final in February 2014, nine years after SAML 2.0. It does the same job as a SAML assertion, and almost every field has a twin.

Seeing the twins side by side is the fastest way to carry everything from lessons 3 to 5 across, and to see which SAML problems OIDC removes and which it keeps.

**Animation: Every SAML check has an OIDC twin**
1. Left, SAML 2.0 (2005); right, OpenID Connect (2014). Same roles: the IdP vouches, the app verifies.
2. Who speaks and about whom: Issuer and iss; persistent NameID and sub. Key local accounts on the pair in both worlds.
3. For whom: AudienceRestriction and aud. In OIDC the audience is the app's client_id, which the app must find in aud.
4. For which login: InResponseTo and nonce bind the statement to a request this browser started, blocking injection and replay.
5. Until when, and how fresh: NotOnOrAfter and exp; AuthnInstant and auth_time, which an app can test against its own max age.
6. Where the keys come from: SAML metadata with KeyDescriptor elements; OIDC discovery with a jwks_uri. Lesson 9 covers both.

```
# The same login as lesson 3, expressed as an OIDC ID token payload
# (decoded JWT; the comments name the SAML field doing the same job).
id_token_claims = {
    "iss": "https://idp.corp.example",   # saml:Issuer
    "sub": "u-5c1e9",                     # persistent NameID
    "aud": "app-web",                     # AudienceRestriction (a client_id here)
    "nonce": "n-48d1",                    # InResponseTo, tying it to this login
    "iat": 1794560405,                    # IssueInstant
    "exp": 1794560705,                    # Conditions NotOnOrAfter
    "auth_time": 1794560401,              # AuthnStatement AuthnInstant
    "sid": "s-77",                        # AuthnStatement SessionIndex
    "groups": ["finance"],                # AttributeStatement (a custom claim)
}
# Signed as JWS: the signature covers these exact base64url bytes, so there is
# no canonicalization step and no ID-based reference to wrap.
```
*Illustrative values. iat, exp and auth_time are seconds since 1970 (13 November 2026, about 09:00 UTC).*

**What OIDC removes.** A JWS signature (JSON Web Signature, from the JWT lesson) covers the exact base64url bytes of header and payload. There is no canonicalization, no ID-based reference into a larger document, and no second element that the app could read instead, so the whole wrapping family of lessons 6 and 7 has no equivalent. In the authorization code flow the ID token arrives in the token response, server to server, rather than in a browser form post: back-channel presentation, which NIST recommends at FAL2 and above. Discovery and JWKS make key rollover automatic.

**What OIDC keeps.** The ID token is still a statement that someone presents, so every claim check remains (iss, aud, nonce, exp). The OAuth course showed its own classic validation bugs: alg none, algorithm confusion, untrusted kid and jku, and Storm-0558, where keys from a mixed key list were trusted for the wrong issuer. And an IdP whose signing key is stolen can be forged in either protocol.

**Predict:** A team migrates every app from SAML to OIDC and announces that Golden SAML (lesson 13) is no longer a risk for them. Are they right?

*Answer:* Only about the name. Golden SAML is not a flaw in SAML: it is the theft of the IdP's signing key, after which the attacker signs whatever they like. If the OIDC provider's signing key is stolen, ID tokens and access tokens can be forged the same way, and every app that trusts that key accepts them. Storm-0558, from the OAuth course, was exactly a forged-token incident with a stolen signing key.

What the migration does remove is the XML verification bug class. What it does not remove is the need to guard the signing key and to correlate app logins with the IdP's own issuance logs.

**Choosing in practice.** New applications are usually built on OIDC: JSON, libraries in every language, and one protocol for both login (OIDC) and API access (OAuth). SAML remains common in enterprise software, and many SaaS products (software as a service: applications rented over the web) offer SAML for SSO, so security teams handle both. Whichever is used, the rules are the same: let a maintained library do the cryptography, configure it strictly, and never accept one protocol's token where the other is expected.

> **key:** SAML and OIDC answer the same questions: who issued this, about whom, for which app, for which login, until when, signed with which key. Learn the questions, and either protocol's fields become a checklist.

**Quiz:** Why does a JWS-signed ID token not suffer from XML signature wrapping?
A. JSON is encrypted
B. ID tokens are always sent over TLS
C. OIDC forbids attributes
D. The signature covers the exact bytes of the token itself, with no reference to an element elsewhere in a larger document

*Answer:* D. The signature covers the exact bytes of the token itself, with no reference to an element elsewhere in a larger document. Wrapping exploits the distance between what a Reference points to and what the app reads. A JWS has no references: the app parses the same bytes that were signed. TLS protects the channel, not the verification logic.

**Quiz:** Which SAML check corresponds to an OIDC relying party comparing the ID token's nonce with the value it stored before redirecting?
A. Checking AudienceRestriction
B. Checking InResponseTo against an AuthnRequest this session sent
C. Checking the Issuer
D. Checking SessionNotOnOrAfter

*Answer:* B. Checking InResponseTo against an AuthnRequest this session sent. Both bind the statement to a login request that this browser session started, which stops an attacker injecting a response or ID token obtained elsewhere.

## Lesson 9: Setting up trust: metadata, signing certificates and key rollover

Lesson 1 said an SP stores the IdP's identifier, login address and signing certificate. Typing those by hand into every app is slow and error-prone, so SAML defines **metadata**: an XML document in which each party describes itself. The IdP's metadata names its entity ID, its SSO endpoints and bindings, and its keys; the SP's names its entity ID and its Assertion Consumer Service URLs. Each side imports the other's file, or a URL where it is published.

OIDC's equivalent, from the OAuth course, is the discovery document at `/.well-known/openid-configuration` with a `jwks_uri` pointing at the provider's public keys.

```
<md:EntityDescriptor entityID="https://idp.corp.example"
    validUntil="2026-12-13T00:00:00Z"
    xmlns:md="urn:oasis:names:tc:SAML:2.0:metadata">
  <md:IDPSSODescriptor
      protocolSupportEnumeration="urn:oasis:names:tc:SAML:2.0:protocol">
    <md:KeyDescriptor use="signing">        <!-- current key -->
      <ds:KeyInfo><ds:X509Data><ds:X509Certificate>MIIC...old
      </ds:X509Certificate></ds:X509Data></ds:KeyInfo>
    </md:KeyDescriptor>
    <md:KeyDescriptor use="signing">        <!-- next key, published early -->
      <ds:KeyInfo><ds:X509Data><ds:X509Certificate>MIIC...new
      </ds:X509Certificate></ds:X509Data></ds:KeyInfo>
    </md:KeyDescriptor>
    <md:SingleSignOnService
        Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
        Location="https://idp.corp.example/sso"/>
  </md:IDPSSODescriptor>
</md:EntityDescriptor>
```
*IdP metadata during a key rollover (shortened). Each KeyDescriptor with use="signing" is a key the SP should accept from this entity ID, and only from it.*

**The parts that matter for security.** `entityID` is the name every assertion's Issuer must match. `KeyDescriptor` holds a key, with `use` set to `signing` or `encryption`; the SAML metadata standard lets an entity list several. When metadata is published as a standalone document, its root must carry `validUntil` or `cacheDuration`, so consumers know when to fetch it again.

**Certificates as key wrappers.** The OWASP SAML cheat sheet notes that X.509 certificates (the standard certificate format, which binds a name to a public key) in SAML are mostly just a container for the public key, and that configuring an SP with one specific IdP certificate is akin to certificate pinning. It recommends RSA keys of at least 2048 bits and SHA-256 or stronger for certificate signatures, never SHA-1. Signing keys live for years, so plan their successor: NIST IR 8547 deprecates RSA and elliptic-curve signatures after 2030 and disallows them after 2035. Track when your IdP and SAML or OIDC libraries support post-quantum signatures such as ML-DSA (FIPS 204, a lattice-based scheme).

```
import hashlib

# What the SP learned from each IdP's metadata, keyed by entity ID (issuer).
# During a rollover the IdP publishes the old and the new signing certificate.
TRUST = {
    "https://idp.corp.example": {
        "sso_url": "https://idp.corp.example/sso",
        "signing_sha256": {"9f2c...old", "41ab...new"},
    },
    "https://partner-idp.example": {
        "sso_url": "https://partner-idp.example/saml",
        "signing_sha256": {"c07e...p1"},
    },
}

def fingerprint(cert_der: bytes) -> str:
    return hashlib.sha256(cert_der).hexdigest()

def key_ok(issuer: str, cert_fp: str) -> bool:
    # The key must belong to THIS issuer, never "any key we trust"
    # and never a certificate the message carries in its own KeyInfo.
    entry = TRUST.get(issuer)
    return entry is not None and cert_fp in entry["signing_sha256"]

print(key_ok("https://idp.corp.example", "41ab...new"))      # new key, right issuer
print(key_ok("https://idp.corp.example", "c07e...p1"))       # partner's key, wrong issuer
print(key_ok("https://evil.example", "41ab...new"))          # unknown issuer
print(len(fingerprint(b"example certificate bytes")), "hex characters in a SHA-256 fingerprint")

# Output:
# True
# False
# False
# 64 hex characters in a SHA-256 fingerprint
```
*The rule from the Storm-0558 case in the OAuth course, applied to SAML: a key is acceptable only for the issuer whose metadata listed it, and never because the message carried it.*

**Rollover without an outage.** Keys must change, but every SP has to learn the new key before the IdP starts using it. The pattern: publish the new key alongside the old one; wait until SPs have refreshed metadata; switch signing to the new key; then remove the old one. AD FS's automatic certificate rollover works this way: Microsoft's incident guidance notes that a new *secondary* certificate is promoted to primary after a default of five days, and that rotating only once after a compromise leaves the previous certificate working.

**Animation: A planned signing-key rollover**
1. Steady state: the IdP signs with the old key, and SPs trust exactly that key.
2. Day 10: the new key appears in metadata as a second signing key. SPs that refresh now trust both; the IdP still signs with the old one.
3. Day 15: after the grace period (five days by default for AD FS's secondary certificate) the IdP switches to signing with the new key.
4. Day 20: the old key leaves the metadata and SPs stop trusting it. In a planned rollover the overlap is a feature: no SP ever sees a key it does not know.
5. After a key theft the same overlap is a hole: while the old key is still trusted anywhere, the thief can sign. That is why emergency rotation is done twice (lesson 14).

**The administrative side of trust.** Trust is also a configuration that someone can change. Whoever can add a new trusted IdP, or a new federated domain, to a tenant can mint identities for its users without stealing any key. MITRE ATT&CK (MITRE's public knowledge base of attacker techniques) notes that an adversary with enough permissions can establish a new federation trust with their own AD FS server. Mandiant listed adding a federated IdP among the techniques used by UNC2452 (the actor behind the SolarWinds intrusions, since merged into APT29, an advanced persistent threat group that MITRE attributes to Russia's foreign intelligence service, the SVR) and other actors to move into Microsoft 365, and in August 2023 Okta described attackers who, after taking over Super Administrator accounts, configured a second IdP to impersonate users (lesson 13).

> **key:** Treat the IdP's signing keys and the configuration that says which IdPs and keys are trusted as tier 0 (Microsoft's name for the assets that control every identity in an organisation): the same protection as domain controllers (the servers that hold Active Directory's accounts and keys). Anyone who can change either can become any user without touching a password.

> **tip:** Defender view: alert on changes to federation settings and trusted IdPs (Okta's System Log event type `system.idp.lifecycle.create` for a new IdP; Microsoft Entra's audit activity for setting federation settings on a domain), on new signing certificates, and on SP-side metadata edits. These changes are rare, so every one deserves a human look.

**Quiz:** An SP's library verifies a SAML signature using the certificate in the response's own KeyInfo element. What can an attacker do?
A. Sign an assertion with any key of their own and include its certificate, so verification succeeds
B. Nothing, the certificate proves who signed
C. Only replay old assertions
D. Only cause a denial of service

*Answer:* A. Sign an assertion with any key of their own and include its certificate, so verification succeeds. A certificate in the message proves only that the message was signed with the key in that certificate. The trust decision must come from the IdP's metadata the SP stored in advance; Somorovsky's paper lists untrusted KeyInfo keys among the bugs it found.

**Quiz:** During a planned rollover, why does the IdP publish the new key in metadata days before signing with it?
A. To give attackers less time
B. Because certificates take days to issue
C. So every SP has refreshed its metadata and trusts the new key before the first assertion signed with it arrives
D. To keep the metadata file small

*Answer:* C. So every SP has refreshed its metadata and trusts the new key before the first assertion signed with it arrives. SPs refresh metadata on their own schedules. Publishing first and switching later means no SP ever receives an assertion signed with a key it does not know, so logins do not break.

## Lesson 10: Sessions across apps: IdP session, app sessions and logout

Ana logs in at 09:00 and uses mail, the wiki and payroll. How many sessions exist? At least four: one at the IdP and one in each app, each with its own cookie and its own clock. And the assertions that started the app sessions were valid for only five minutes each.

NIST SP 800-63C spells this out: the RP manages its sessions separately from any sessions at the IdP, and the assertion's validity period is independent of both. In most cases the RP's session far outlives the assertion. And, crucially, the IdP terminating the subscriber's session at the IdP will not necessarily terminate any sessions that subscriber has at downstream RPs.

**Animation: One IdP session, many app sessions**
1. 09:00: Ana authenticates at the IdP (IdP session until 20:00) and opens mail. A five-minute assertion starts an eight-hour mail session.
2. 10:00 and 11:00: wiki and payroll get their own assertions from the existing IdP session, with no password prompt, and start their own sessions.
3. 12:00: Ana's account is disabled at the IdP. The IdP session ends. Mail and wiki sessions run on until 17:00 and 18:00: nobody told them.
4. With back-channel logout or shared signals, the IdP tells each app at 12:00 and every session ends within moments.

**SAML's tools.** The AuthnStatement's `SessionIndex` names the IdP session, and `SessionNotOnOrAfter` tells the SP when to end its own session; the web SSO profile says the SP SHOULD discard the session then, unless the user logs in again. SAML also defines a **Single Logout** profile (SLO), in which the IdP and SPs pass logout requests to each other so that every session the user started is ended.

**OIDC's tools.** An ID token carries `auth_time` (when the user really authenticated), and a client can send `max_age` to demand a recent login. For logout there are three OpenID specifications: *RP-Initiated Logout* (an app asks the IdP to end its session), *Front-Channel Logout* (the IdP loads each app's logout URL in a hidden iframe in the browser) and *Back-Channel Logout* (the IdP calls each app directly, server to server). The front-channel specification itself warns that browsers blocking third-party content can stop those iframes from reaching the app's cookies.

**Back-channel logout in detail.** The IdP POSTs a **Logout Token**, a JWT like an ID token, to each app's registered logout URL. It must contain `iss`, `aud`, `iat`, `exp`, `jti` and an `events` claim naming `http://schemas.openid.net/event/backchannel-logout`, plus `sub`, `sid` (session ID) or both; a `nonce` is prohibited, so a logout token can never be mistaken for an ID token. Without `sid`, all of that user's sessions at the app end. The app answers 200 on success and 400 on a bad token. The cost: each app needs a server-side way to find and kill sessions, and its logout URL must be reachable from the IdP.

```
BCL_EVENT = "http://schemas.openid.net/event/backchannel-logout"
SESSIONS = {"s1": {"sub": "u-5c1e9", "sid": "idp-sess-77"},
            "s2": {"sub": "u-5c1e9", "sid": "idp-sess-80"},
            "s3": {"sub": "u-a0b44", "sid": "idp-sess-81"}}
used_jti = set()

def back_channel_logout(claims):
    # claims: payload of a logout token whose signature, iss, aud and exp
    # were already checked exactly as for an ID token
    if BCL_EVENT not in claims.get("events", {}):  return "400: not a logout token"
    if "nonce" in claims:                          return "400: nonce is prohibited"
    if "sub" not in claims and "sid" not in claims: return "400: needs sub or sid"
    if claims["jti"] in used_jti:                  return "400: replayed"
    used_jti.add(claims["jti"])
    ended = [k for k, s in SESSIONS.items()
             if ("sid" in claims and s["sid"] == claims["sid"])
             or ("sid" not in claims and s["sub"] == claims["sub"])]
    for k in ended:
        del SESSIONS[k]
    return f"200: ended {ended}"

print(back_channel_logout({"jti": "j1", "sid": "idp-sess-77", "events": {BCL_EVENT: {}}}))
print(back_channel_logout({"jti": "j2", "sub": "u-5c1e9", "events": {BCL_EVENT: {}}}))
print(back_channel_logout({"jti": "j2", "sub": "u-5c1e9", "events": {BCL_EVENT: {}}}))
print("still active:", list(SESSIONS))

# Output:
# 200: ended ['s1']
# 200: ended ['s2']
# 400: replayed
# still active: ['s3']
```
*An app's back-channel logout endpoint, after the usual JWT validation. Rejecting a repeated jti is optional in the specification, and cheap.*

**Beyond logout: shared signals.** The OpenID Foundation's **Shared Signals Framework** lets an IdP and apps send each other security events as they happen. Its **Continuous Access Evaluation Profile** (CAEP, a final specification since September 2025) defines events such as *session revoked*, *credential change*, *token claims change*, *assurance level change*, *device compliance change* and *risk level change*. NIST SP 800-63C describes shared signaling and requires its use to be written into the trust agreement.

**How long sessions should last.** The authentication course gave NIST's limits: at AAL2 reauthenticate at least every 24 hours with at most 1 hour of inactivity, at AAL3 every 12 hours and 15 minutes. After its 2023 support incident (lesson 15) Okta set its admin console defaults to a 12-hour session and 15-minute idle timeout, citing NIST AAL3.

> **warn:** Offboarding gap: disabling a user at the IdP stops new logins, not existing app sessions or refresh tokens. A complete offboarding or account-takeover response also ends sessions in each app: through back-channel logout or signals where supported, through the app's admin API or SCIM deactivation (next lesson) where not.

> **tip:** Defender view: for each critical app, know its session lifetime and whether it receives logout or CAEP signals. During an incident, list which apps had active sessions for the account (from their sign-in logs) and confirm each one ended, rather than trusting the IdP's disable button.

**Quiz:** Ana's account is disabled at the IdP at noon. Ana's mail app session was created at 09:00 with an 8-hour lifetime, and the app supports no logout signals. When can an attacker holding Ana's mail cookie stop using it?
A. At noon
B. At 17:00, when the mail session expires, unless someone ends it in the mail app
C. Five minutes after the assertion was issued
D. Immediately, because the cookie was issued by the IdP

*Answer:* B. At 17:00, when the mail session expires, unless someone ends it in the mail app. The mail session is the mail app's own; the assertion's five-minute validity only governed when it could be presented. Without logout or signals, the cookie works until its own expiry or an admin kills it in the app.

**Quiz:** Why does an OIDC Logout Token forbid the nonce claim?
A. Nonces are too long
B. Because logout tokens are not signed
C. Because the IdP does not know the nonce
D. So a logout token can never be accepted in place of an ID token

*Answer:* D. So a logout token can never be accepted in place of an ID token. The specification prohibits nonce in logout tokens; ID tokens from an authentication request carry one. Together with the events claim, that keeps the two JWT types from being confused.

## Lesson 11: SCIM provisioning: creating and removing accounts in every app

SSO answers "who is logging in". It does not create Ana's account in the payroll app, set Ana's role, or delete the account when Ana leaves. NIST calls the app's copy the **RP subscriber account** and notes that it has a life cycle separate from the IdP's account. Three ways to manage it:

- **Manual**: an admin creates and removes accounts by hand. Removal is the step that gets forgotten.
- **Just-in-time (JIT) provisioning**: the app creates the account the first time a valid assertion arrives, from its attributes. Easy, but the app hears nothing when the user leaves, because a leaver never logs in again.
- **SCIM push**: the IdP calls an API in the app whenever a user is created, changed or removed.

**SCIM** (System for Cross-domain Identity Management) is an IETF standard published in September 2015 as RFC 7643 (the core schema for users, groups and extensions) and RFC 7644 (the protocol). It is plain JSON over HTTP, with media type `application/scim+json`. The roles reuse familiar words in a confusing way: the **SCIM client** is the IdP (it pushes changes) and the **SCIM service provider** is the app (it serves the `/Users` and `/Groups` endpoints).

Two identifiers matter. `id` is assigned by the app, MUST be stable and never reassigned, and the client may not set it. `externalId` is the IdP's own identifier for the user, which the app stores so both sides can match records. The `active` attribute is a Boolean whose exact meaning the app defines; RFC 7643's typical example is that true means the user can log in and false means the account is suspended.

**Animation: Joiner, mover, leaver: SCIM keeps every app in step**
1. Joiner: HR records a new hire. The IdP creates Ana's identity and pushes an account to each app it provisions.
2. Mover: Ana joins Finance. The IdP updates group membership, and the app maps the group to a role.
3. Leaver: HR ends Ana's employment. The IdP deactivates Ana's identity and tells every app the same minute.
4. The app suspends the account and, if it is built well, also ends Ana's open sessions and revokes Ana's tokens. SCIM itself does not require that part.

```
POST /scim/v2/Users HTTP/1.1
Host: app.example.com
Authorization: Bearer <SCIM token issued to the IdP>
Content-Type: application/scim+json

{"schemas": ["urn:ietf:params:scim:schemas:core:2.0:User"],
 "userName": "ana@corp.example", "externalId": "E1042",
 "name": {"givenName": "Ana", "familyName": "Silva"}, "active": true}

HTTP/1.1 201 Created
{"id": "2819c223-7f76-453a", "userName": "ana@corp.example", ...}

PATCH /scim/v2/Users/2819c223-7f76-453a HTTP/1.1
Authorization: Bearer <SCIM token issued to the IdP>
Content-Type: application/scim+json

{"schemas": ["urn:ietf:params:scim:api:messages:2.0:PatchOp"],
 "Operations": [{"op": "replace", "value": {"active": false}}]}
```
*Create and deactivate, in the RFC 7644 message format (illustrative values; the user ID is shortened).*

```
import hmac, secrets

SCIM_TOKEN = secrets.token_urlsafe(32)     # issued to the IdP only; rotate it
USERS, SESSIONS = {}, {"u-1": ["sess-a", "sess-b"]}

def scim(method, path, token, body=None):
    if not hmac.compare_digest(token, SCIM_TOKEN):
        return 401, "unauthorized"
    if method == "POST" and path == "/Users":
        uid = "u-" + str(len(USERS) + 1)        # "id" is always set by the app
        USERS[uid] = {"userName": body["userName"],
                      "externalId": body.get("externalId"), "active": True}
        return 201, uid
    if method == "PATCH" and path.startswith("/Users/"):
        uid = path.split("/")[2]
        for op in body["Operations"]:
            if op["op"] == "replace" and op["value"].get("active") is False:
                USERS[uid]["active"] = False
                ended = SESSIONS.pop(uid, [])   # deactivation must also end sessions
                return 200, f"deactivated {uid}, ended {len(ended)} sessions"
    return 400, "unsupported"

print(scim("POST", "/Users", SCIM_TOKEN,
           {"userName": "ana@corp.example", "externalId": "E1042"}))
print(scim("PATCH", "/Users/u-1", SCIM_TOKEN,
           {"Operations": [{"op": "replace", "value": {"active": False}}]}))
print(scim("POST", "/Users", "guessed-token", {"userName": "x@evil.example"}))

# Output:
# (201, 'u-1')
# (200, 'deactivated u-1, ended 2 sessions')
# (401, 'unauthorized')
```
*A toy SCIM endpoint: constant-time token check, app-assigned id, and deactivation that also ends sessions.*

**SCIM's own risks.** A SCIM token is a bearer credential that can create users and change group membership in the app: if groups map to roles, it can create administrators. RFC 7644 requires bearer tokens to have enough entropy to resist guessing, a limited lifetime, and TLS for every exchange. In practice: issue the token only to the IdP, store it in the IdP's secret store, scope it to provisioning, rotate it, and restrict the endpoint to the IdP's published addresses where the app allows that.

**Matching accounts.** When provisioning meets accounts that already exist, NIST requires *account resolution* to use attributes sufficient to uniquely identify the subscriber before linking. Matching on a display name or an email address alone can attach Ana's new identity to someone else's old account.

> **warn:** Deprovisioning is more than `active: false`. A leaver's access also lives in open sessions, refresh tokens, personal API keys and OAuth grants the user created inside the app. Check what your apps do on SCIM deactivation; if the answer is "only blocks the next login", add the rest to the offboarding runbook.

> **tip:** Defender view: log every SCIM call in the app (operation, target user, groups changed, token used, source IP). Alert on SCIM adding users to admin groups, on SCIM calls from addresses that are not the IdP, and on accounts that exist in an app but have no matching active identity in the IdP: orphans that nobody will ever deprovision.

**Quiz:** A company uses JIT provisioning only. Ana leaves and is disabled at the IdP. What remains in each app?
A. Nothing: JIT accounts are deleted at logout
B. Only Ana's email address
C. Ana's app account, with whatever data and API keys it holds, because the app is never told Ana left
D. A SCIM error

*Answer:* C. Ana's app account, with whatever data and API keys it holds, because the app is never told Ana left. JIT creates accounts on login and hears nothing on departure. The account and anything attached to it stay until someone removes them, which is why push provisioning or regular access reviews are needed.

**Quiz:** Which statement about the SCIM bearer token an app issues to the IdP is right?
A. If group membership maps to roles, it can effectively create administrators, so it needs secret-store handling, scoping and rotation
B. It is harmless because it cannot log anyone in
C. It can be shared with the help desk for manual fixes
D. SCIM tokens never expire by design

*Answer:* A. If group membership maps to roles, it can effectively create administrators, so it needs secret-store handling, scoping and rotation. A provisioning credential that can create users and set groups is an administrative credential. RFC 7644 also requires sufficient entropy, a limited lifetime and TLS.

## Lesson 12: Conditional access: deciding at sign-in, and what happens after

So far the IdP's decision was binary: right password and MFA, issue the assertion. **Conditional access** makes it depend on context. Microsoft describes its Entra Conditional Access policies, at their simplest, as if-then statements: *if* a user wants to access a resource, *then* they must complete an action, such as MFA. The inputs are **signals**: the user and their groups, the IP address and location, the device (its platform, and whether it is managed and compliant), the application, and a computed risk score. The outputs are **decisions**: block, grant, or grant only after extra requirements such as MFA or a compliant device.

Two details from Microsoft's documentation shape everything else: policies are enforced *after* first-factor authentication, and when several policies apply to a sign-in, *all* of them must be satisfied.

**The zero trust vocabulary.** NIST SP 800-207, *Zero Trust Architecture* (August 2020), separates a **policy decision point** (PDP: the component that decides, made of a policy engine and a policy administrator) from a **policy enforcement point** (PEP: the component that lets the request through or not). In federated SSO the IdP is the PDP for application access: it decides whether to issue an assertion or token. Each app is a PEP: it enforces by accepting only valid assertions, and then by its own session.

**Animation: Signals in, a decision out, a token as the result**
1. Every sign-in brings signals. Every applicable policy is evaluated against them; a block from any policy wins.
2. Staff member, unmanaged laptop, no MFA yet: the all-users MFA policy applies, so the IdP challenges for MFA.
3. Admin on a managed device who used push MFA: the admin policy needs phishing-resistant MFA, so another challenge.
4. Same admin with a FIDO2 security key on a managed device: every applicable policy is satisfied, and the IdP issues the token.
5. Same admin and key, but the sign-in risk is high: the block policy applies and wins over everything else.

```
# Toy policy decision point. Like Entra Conditional Access, EVERY policy that
# applies must be satisfied, and a block from any of them wins.
POLICIES = [  # (name, applies to these sign-ins, then: "block" or required controls)
    ("block legacy protocols", lambda s: s["client"] == "legacy", "block"),
    ("block high sign-in risk", lambda s: s["risk"] == "high", "block"),
    ("all users need MFA", lambda s: True, {"mfa"}),
    ("admins need phishing-resistant MFA and a managed device",
     lambda s: "admins" in s["groups"], {"fido2", "managed"}),
]

def decide(s):
    have = {s["device"]} | ({"mfa"} if s["mfa"] else set()) | \
           ({"fido2"} if s["mfa"] == "fido2" else set())
    need = set()
    for name, applies, then in POLICIES:
        if applies(s):
            if then == "block":
                return f"block  ({name})"
            need |= then
    missing = need - have
    return "grant" if not missing else f"challenge for {sorted(missing)}"

print(decide({"groups": ["staff"], "client": "browser", "risk": "low",
              "device": "unmanaged", "mfa": None}))
print(decide({"groups": ["admins"], "client": "browser", "risk": "low",
              "device": "managed", "mfa": "push"}))
print(decide({"groups": ["admins"], "client": "browser", "risk": "low",
              "device": "managed", "mfa": "fido2"}))
print(decide({"groups": ["admins"], "client": "browser", "risk": "high",
              "device": "managed", "mfa": "fido2"}))

# Output:
# challenge for ['mfa']
# challenge for ['fido2']
# grant
# block  (block high sign-in risk)
```
*A toy policy decision point following the two rules above. Real products add many more conditions and controls.*

**The gap after the decision.** Conditional access runs when a token or assertion is *issued*. Afterwards the app trusts its session cookie, and the OAuth course showed that bearer tokens work for whoever holds them. If a session cookie or token is stolen after a perfectly compliant sign-in, from a malware-infected laptop or a support file (lesson 15), the replay may never meet a policy again. Ways to close the gap:

- **Short lifetimes** for tokens and sessions, so stolen ones expire.
- **Binding** a session to something the thief lacks: Okta added an option that forces admins to reauthenticate when a session is reused from a different network (ASN, autonomous system number); the authentication course mentioned device-bound session credentials.
- **Continuous evaluation**: CAEP signals (lesson 10) let the IdP tell apps that risk, device compliance or credentials changed, so they can end sessions mid-way.
- **Step-up** for sensitive actions: ask for fresh authentication before changing MFA, adding an IdP or exporting data.

**Common policy mistakes.** *Exclusions that grow*: emergency (break-glass) accounts and service accounts are often excluded, and the list gets longer each year; review it. *Legacy protocols*: Microsoft lists blocking sign-ins that use legacy authentication protocols among the common policies. *Untested changes*: a block policy can lock out the whole company, so Microsoft provides a report-only mode and a What If tool to test policies first. And *trusting location alone*: Okta noted that most of the indicators in its 2023 support incident were commercial VPN (virtual private network) nodes, so an attacker's address can look ordinary.

> **key:** Conditional access decides at the moment of issuance. Everything after that moment is protected by token lifetime, session binding and signals, so a policy is only as strong as the session it produces.

**Quiz:** A user passed every conditional access policy at 09:00 and their session cookie was stolen at 10:00. The thief replays it from another country at 10:05. What is the most likely result without session binding or continuous evaluation?
A. Blocked, because the location policy runs again
B. The IdP asks the thief for MFA
C. The cookie stops working when it changes country
D. Accepted by the app until the session expires, because the policy ran when the session was issued

*Answer:* D. Accepted by the app until the session expires, because the policy ran when the session was issued. The app enforces its own session; policies ran at token issuance. Binding the session to network or device, short lifetimes or CAEP signals are what make the replay fail.

**Quiz:** Two Conditional Access policies apply to a sign-in: one requires MFA and one requires a compliant device. What does Entra require?
A. Either MFA or a compliant device
B. Both MFA and a compliant device
C. Only the newer policy
D. Only the stricter policy

*Answer:* B. Both MFA and a compliant device. Microsoft's documentation: when multiple policies apply, all applicable policies must be satisfied, so the user needs MFA and a compliant device.

## Lesson 13: IdP compromise and Golden SAML: forging the whole federation

Every check in lessons 5 to 9 assumes one thing: only the IdP can produce a valid signature. If someone else holds the IdP's **token-signing private key**, they can write any assertion they like, for any user, with any roles and any lifetime, sign it, and every SP that trusts that key will accept it. No password, no MFA, no visit to the IdP.

In November 2017 Shaked Reiner of CyberArk Labs (the research team of the identity security company CyberArk) named this **Golden SAML**. The name deliberately echoes the *golden ticket* of **Kerberos** (the login ticket protocol of Windows domains), introduced by Benjamin Delpy (author of Mimikatz, an open-source tool that pulls passwords and Kerberos tickets from Windows memory) and Skip Duckwall: a ticket forged with the key of the domain's krbtgt account (the built-in account whose key signs login tickets), which the domain accepts for any user. Reiner described Golden SAML as an *IdP forging attack*, and stressed that it is not a vulnerability in SAML 2.0, AD FS or any SP: it is what possession of the signing key means.

**Animation: A forged assertion never touches the IdP**
1. Normal login: the employee authenticates at AD FS (with MFA), which signs an assertion that the browser posts to the cloud app.
2. Earlier, the attacker gained administrative control of the AD FS server and copied the token-signing private key.
3. Now the attacker writes an assertion naming any user and role, signs it themselves, and posts it straight to the cloud app.
4. The app grants a session as that user. AD FS logged nothing for this login, because it never happened there. That absence is the main clue (lesson 14).

**What makes it attractive**, from Reiner's write-up and MITRE ATT&CK technique T1606.002 (*Forge Web Credentials: SAML Tokens*):

- The attacker controls every field: user, roles, validity period.
- Forged assertions can be generated from anywhere, outside the victim's network.
- Changing the impersonated user's password has no effect, and MFA is bypassed because the IdP's MFA step never runs.
- It persists until the signing key is replaced everywhere it is trusted.

What it requires is the key. In an AD FS deployment, Reiner noted, the attacker does not even need Domain Admin rights: access to the AD FS service account is enough to export the key. That is why the AD FS servers, their service account and their key storage are tier-0 assets, like domain controllers.

```
import xml.etree.ElementTree as ET
from toysig import sign, check     # toysig's KEY plays the IdP's signing key

# Someone holding a copy of that key needs nothing else from the IdP:
forged = ET.fromstring('<Assertion ID="f1"><NameID>ceo@corp.example</NameID>'
                       '<Attribute Name="role">GlobalAdmin</Attribute></Assertion>')
sign(forged)
print("signature valid:", check(forged.find("Signature"), forged))

# Output:
# signature valid: True
```
*With toysig from lesson 2: whoever holds the key produces signatures that check() cannot tell apart from the IdP's. Verification proves possession of the key, not that the IdP issued anything.*

**SolarWinds, 2020.** CISA's advisory AA20-352A on the SolarWinds campaign (CISA: the US Cybersecurity and Infrastructure Security Agency) reported that, once inside victim networks, the adversary used escalated Active Directory privileges to compromise the SAML signing certificate, then created "unauthorized but valid tokens" and presented them to services that trust SAML tokens from the environment, such as hosted email, to collect data through authorized APIs. CISA added that it had seen SAML token abuse in some victims where no SolarWinds system was involved, and that Microsoft reported the actor adding new federation trusts to existing infrastructure. Mandiant tracked the actor as UNC2452, later merged into APT29, and listed theft of the AD FS token-signing certificate first among its routes into Microsoft 365. Sygnia, an incident response firm, wrote that this was the first time Golden SAML was known to have been used in the wild.

**Adding a signer instead of stealing one.** MITRE notes the variant from lesson 9: with enough permissions, an adversary can establish a new federation trust with their own AD FS server and use its key. In August 2023 Okta described attackers who first persuaded IT help desks to reset all MFA factors of highly privileged users, then used the resulting Super Administrator access to configure a second IdP as an "impersonation app": in an inbound federation relationship, the attacker's IdP asserted usernames matching real users, and the target org let those identities sign in to its applications. No key was stolen; the trust list was edited.

**Prevention.**

- **Protect the key.** Keep token-signing keys in hardware where possible (an HSM, hardware security module); NIST requires keys used at FAL2 and above by federal IdPs to be protected by FIPS 140 validated mechanisms. Cloud-managed IdPs keep the key off your servers, though Sygnia notes an attacker with tenant admin rights can still add a federation they control.
- **Treat the IdP as tier 0.** Restrict administrative access to privileged access workstations (dedicated hardened admin machines), use just-in-time admin roles, and keep the number of people who can change federation small (MITRE's mitigations).
- **Make a stolen IdP key insufficient.** NIST's FAL3 protects against a compromised IdP by requiring the RP to verify an authenticator the user holds in addition to the assertion (a holder-of-key assertion or an authenticator bound at the RP), for the most sensitive apps.

> **key:** A valid signature proves possession of a key, not that the IdP made a decision. Once the key or the trust list is in an attacker's hands, every SP check passes, so defence moves to protecting the IdP like a domain controller and to correlating SP logins with IdP issuance.

**Quiz:** An attacker holds a stolen AD FS token-signing key. The security team resets every user's password and re-enrols MFA. What is the effect on forged assertions?
A. None: forged assertions never involve passwords or MFA, so they keep working until the key is replaced everywhere it is trusted
B. They stop working, because passwords changed
C. They work only for administrators
D. They work only until the next AD FS reboot

*Answer:* A. None: forged assertions never involve passwords or MFA, so they keep working until the key is replaced everywhere it is trusted. Reiner's write-up and MITRE both make this point: forging bypasses authentication entirely. Only replacing the signing key (twice, lesson 14) and removing the attacker's access stop it.

**Quiz:** In the 2023 attacks Okta described, how did attackers impersonate users without stealing a signing key?
A. By cracking password hashes
B. By wrapping XML signatures
C. By using Super Administrator access to add a second IdP they controlled, whose assertions the org trusted
D. By replaying old assertions

*Answer:* C. By using Super Administrator access to add a second IdP they controlled, whose assertions the org trusted. Okta reported a second IdP configured as an "impersonation app" through inbound federation, with usernames manipulated to match real users. Changing the trust configuration is as powerful as stealing a key, which is why IdP creation events deserve alerts.

## Lesson 14: Detecting forged federation tokens and recovering trust

A forged assertion has a valid signature, the right format and a real user's name. Looking at it alone rarely reveals anything. The reliable signal is what is **missing**: a genuine login leaves a trail at several layers, and a forged one leaves a trail only at the SP.

Sygnia's 2021 guide lays out the trail for on-premises AD FS. A real login produces a Kerberos service ticket request on a domain controller (Windows event **4769**, with the AD FS server as source), then AD FS events **1202** ("The Federation Service validated a new credential") and **1200** ("The Federation Service issued a valid token"), then the SP's sign-in. A Golden SAML login produces only the last one.

**Animation: A real login leaves four traces; a forged one leaves one**
1. Ana logs in at t=0: Kerberos ticket request (4769), credential validated (1202), token issued (1200), cloud sign-in seconds later. Simplified ordering.
2. At t=8 a sign-in for the CEO appears at the cloud app. There is no 4769, no 1202 and no 1200 for it anywhere: AD FS never issued that token.

```
# Hunt: SAML sign-ins at service providers with no matching token issuance at
# the IdP (AD FS event 1200, "The Federation Service issued a valid token").
issued = [  # from the AD FS Security log: (time in seconds, user)
    (1000, "ana"), (1300, "raj"), (2000, "kim"),
]
sp_logins = [  # from the cloud app's sign-in log
    {"t": 1004, "user": "ana", "lifetime_s": 3600},
    {"t": 1302, "user": "raj", "lifetime_s": 3600},
    {"t": 1500, "user": "ceo", "lifetime_s": 86400},   # no issuance, 24-hour token
    {"t": 2001, "user": "kim", "lifetime_s": 3600},
]
WINDOW = 300   # seconds an SP login may lag behind the IdP's issuance

def hunt(issued, logins, usual_lifetime=3600):
    for e in logins:
        matched = any(u == e["user"] and 0 <= e["t"] - t <= WINDOW for t, u in issued)
        reasons = []
        if not matched:
            reasons.append("no IdP issuance")
        if e["lifetime_s"] != usual_lifetime:
            reasons.append(f"unusual lifetime {e['lifetime_s']}s")
        if reasons:
            print(f"ALERT t={e['t']} user={e['user']}: " + ", ".join(reasons))

hunt(issued, sp_logins)

# Output:
# ALERT t=1500 user=ceo: no IdP issuance, unusual lifetime 86400s
```
*The correlation as a hunt over two log extracts. In a SIEM this is a join between the IdP's issuance events and the SP's sign-in log, within a time window.*

**Token anomalies.** CISA's advisory lists what made forged tokens stand out in the SolarWinds response:

- Validity: most organisations' SAML tokens are valid for one hour; 24 hours could be unusual, and exact values to the second are unusual too.
- Timing: a token whose issue time equals its first-use time, since real users take a few seconds.
- No associated login for the account within an hour of the token being generated.
- Missing or unusual MFA details while MFA is enforced: every claim should have a matching IdP entry.

MITRE adds concurrent sessions in different places with the same assertion ID, and, in AWS (Amazon Web Services), AssumeRole or GetFederationToken calls (the API calls that hand out temporary cloud credentials) with no matching SAML assertion log from the trusted IdP.

**Catching the theft itself.** Sygnia lists signals on the AD FS server: certificate export (event **1007** in the CertificateServicesClient-Lifecycle-System log), PowerShell script-block logging (events 4103 and 4104) showing `Export-PfxCertificate` or `certutil -exportPFX` (Windows commands that export a certificate together with its private key into a PFX file), and known dumping tools. For the "add a signer" variant: AD FS event **307** (Federation Service configuration changed) with event **510** details naming an unfamiliar issuance authority, and in the cloud, the audit activity for setting federation settings on a domain. Mandiant recommends alerting on access requests for the AD FS DKM (Distributed Key Manager) container in Active Directory (it holds the secret that decrypts the token-signing certificate stored in the AD FS database, so reading it is a step toward stealing the key), on federation setting changes, and on new credentials added to service principals (application identities in Entra ID).

**Recovery.** Microsoft's Detection and Response Team (DART) and CISA agree on the order: regain administrative control from clean machines first, or the attacker simply steals the new key. Then:

1. **Rotate the token-signing certificate twice.** Microsoft explains why: rotating once still lets the previous certificate work, because AD FS keeps it as a grace-period secondary. MITRE gives the same advice: two rotations in rapid succession invalidate tokens made with the old key.
2. **Update every relying party**, including the cloud tenant's federation settings, so the old certificate is trusted nowhere.
3. **Revoke refresh tokens and sessions** for affected users, then review application credentials, consent grants and mailbox permissions the actor may have added.
4. If confidence is low, CISA's advice: treat the whole identity trust store as compromised and rebuild identity services; Microsoft names breaking federation and moving to cloud-managed identity as the highest-assurance option.

```
# On the AD FS server, from a clean privileged access workstation, AFTER the
# attacker's access has been removed (steps from Microsoft DART, December 2020).

Get-AdfsProperties | Format-List AutoCert*, Certificate*   # rollover settings

# Rotation 1: -Urgent makes a new certificate primary at once, instead of
# staging it as a secondary first.
Update-AdfsCertificate -CertificateType Token-Signing -Urgent

# Rotation 2: create another new certificate (a secondary), so both
# certificates AD FS holds are new before the cloud side is updated.
Update-AdfsCertificate -CertificateType Token-Signing

# Next: update the cloud tenant's federation settings with both new
# certificates and confirm the old thumbprint is gone. (Microsoft's 2020
# steps used the MSOnline module, which retired in 2025; use Microsoft
# Graph PowerShell.) Then revoke refresh tokens for affected users.
```
*The AD FS side of Microsoft's rotation steps (PowerShell). Run only as part of a planned response; relying parties must be updated in the same window or logins break.*

> **warn:** Resetting passwords, re-enrolling MFA or rebuilding one server does not remove a forged-token capability. Until the signing key is replaced everywhere it is trusted and the attacker's access is gone, the actor can mint a fresh login whenever they like.

**Quiz:** Which single detection best separates Golden SAML logins from genuine ones in an AD FS environment?
A. Alerting on every failed login at the SP
B. SP sign-ins with no matching AD FS issuance event (1200) or Kerberos request (4769) for that user and time
C. Alerting on long passwords
D. Blocking SAML logins from outside the office

*Answer:* B. SP sign-ins with no matching AD FS issuance event (1200) or Kerberos request (4769) for that user and time. Forged assertions are created outside AD FS, so the SP sign-in has no upstream partner. Failed logins do not occur, and location rules can be satisfied by an attacker using nearby infrastructure.

**Quiz:** Why does Microsoft's guidance rotate the AD FS token-signing certificate twice after a compromise?
A. Because the first rotation always fails
B. To confuse the attacker
C. Because SAML requires two certificates
D. Because after one rotation the old certificate is kept as a secondary and still works; a second rotation pushes it out

*Answer:* D. Because after one rotation the old certificate is kept as a secondary and still works; a second rotation pushes it out. Normal rollover keeps the previous certificate for a grace period so relying parties can catch up. During a compromise that grace period is exactly what the attacker needs, so the old certificate must be forced out.

## Lesson 15: Case: Okta's support system and the stolen HAR files (2023)

When a web login misbehaves, support teams may ask for a **HAR file** (HTTP Archive): a file recording the browser's HTTP requests and responses, which lets support replicate browser activity. Okta's support asked for them in the normal course of business, and [Okta's advisory](https://sec.okta.com/articles/2023/10/tracking-unauthorized-access-oktas-support-system) put the problem plainly: HAR files can also contain sensitive data, including cookies and session tokens, that malicious actors can use to impersonate valid users.

The authentication course called a session token a password with an expiry date. A HAR file recorded during a live admin session is that password, written to a file and uploaded to someone else's system.

**What happened**, from Okta's root cause analysis of 3 November 2023. From 28 September to 17 October 2023 a threat actor had unauthorized access to Okta's customer support case management system and to files associated with **134 customers**, under 1% of Okta's customers. Some were HAR files containing session tokens, and the actor used them to hijack the legitimate Okta sessions of **5 customers**. Okta's production service was not affected.

The way in was a service account stored in the support system itself, with permission to view and update cases. Its username and password had been saved into an employee's **personal Google profile** in Chrome on an Okta-managed laptop; Okta judged the most likely exposure to be the compromise of that personal account or a personal device.

**Animation: Days from first access, 28 September 2023**
1. Day 0 (28 Sep): the actor starts using the stolen service account in the support system, and that day runs and downloads a report of support system users.
2. Day 1 (29 Sep): 1Password, a password manager company, detects suspicious activity in its own Okta instance and reports it. Day 4 (2 Oct): BeyondTrust, a privileged access security vendor, reports it too.
3. Day 15 (13 Oct): BeyondTrust gives Okta an attacker IP address. With it, Okta finds file-access events its earlier searches missed, and on day 19 disables the account.
4. Day 20 (18 Oct): Cloudflare, a web infrastructure and security company, detects the actor in its Okta instance and contacts Okta first. Day 22 (20 Oct): Okta's public advisory.
5. Day 36 (3 Nov): root cause published. Day 62 (29 Nov): Okta finds the day-0 report held names and emails of all support system users, so every customer is told.

**Why it took 14 days.** Okta's analysis is unusually candid about detection. Opening a file attached to a support case generates one log event type. Going directly to the support system's Files tab, as the actor did, generates a different event type with a different record ID. Okta's searches focused on case access, so for 14 days they did not find the downloads, until BeyondTrust's IP address led to the other events. A late-arriving log batch also hid the actor's final hours at first.

**What the victims saw.** [Cloudflare wrote](https://blog.cloudflare.com/how-cloudflare-mitigated-yet-another-okta-compromise/) that the actor used an open Okta session with administrative privileges, which appeared to be hijacked from a support ticket a Cloudflare employee had created, and compromised two employee accounts within Okta; Cloudflare detected this more than 24 hours before Okta notified it. [1Password reported](https://1password.com/blog/okta-incident) that it detected and stopped the activity in its Okta instance on 29 September and found no user data accessed.

**The wider scope.** [On 29 November](https://sec.okta.com/articles/october-security-incident-recommended-actions) Okta reported that the report the actor ran on 28 September contained the names and email addresses of **all** customer support system users, affecting all its Workforce Identity Cloud and Customer Identity Solution customers except those in its separate FedRAMP High and DoD IL4 environments (clouds authorised for US government and Department of Defense data). For 99.6% of users the only contact data were name and email, but many of those users were Okta administrators, so Okta warned of targeted phishing and social engineering.

**Fixes Okta announced:** disabling the service account; blocking personal Google profiles in Chrome on managed laptops; more monitoring of the support system; **admin session binding**, which forces reauthentication when an admin session is reused from a different network (ASN); admin console defaults of a 12-hour session and 15-minute idle timeout; and recommending phishing-resistant MFA for all administrators.

```
import json

SECRET_HEADERS = {"authorization", "cookie", "set-cookie", "x-csrf-token"}

def sanitize_har(har: dict) -> dict:
    """Blank credentials before a HAR file leaves your machine."""
    for entry in har["log"]["entries"]:
        for part in (entry["request"], entry["response"]):
            for h in part.get("headers", []):
                if h["name"].lower() in SECRET_HEADERS:
                    h["value"] = "REDACTED"
            for c in part.get("cookies", []):
                c["value"] = "REDACTED"
        for q in entry["request"].get("queryString", []):
            if q["name"].lower() in {"code", "token", "access_token", "samlresponse"}:
                q["value"] = "REDACTED"
        if "postData" in entry["request"]:      # login forms, SAMLResponse posts
            entry["request"]["postData"]["text"] = "REDACTED"
    return har

har = {"log": {"entries": [{
    "request": {"url": "https://corp.okta.example/app", "headers": [
        {"name": "Cookie", "value": "sid=102Xk9...; DT=..."},
        {"name": "User-Agent", "value": "Mozilla/5.0"}],
        "cookies": [{"name": "sid", "value": "102Xk9..."}], "queryString": []},
    "response": {"headers": [{"name": "Set-Cookie", "value": "sid=102Xk9..."}],
                 "cookies": []}}]}}

clean = sanitize_har(har)
print(json.dumps(clean["log"]["entries"][0]["request"]["headers"]))
print(json.dumps(clean["log"]["entries"][0]["response"]["headers"]))

# Output:
# [{"name": "Cookie", "value": "REDACTED"}, {"name": "User-Agent", "value": "Mozilla/5.0"}]
# [{"name": "Set-Cookie", "value": "REDACTED"}]
```
*Sanitise before sharing: blank cookies, authorization headers, tokens in URLs and form bodies. Okta's advice: sanitise all credentials and cookies or session tokens in a HAR file before sharing it.*

> **key:** Session tokens are credentials, wherever they are written down: HAR files, logs, screenshots, crash dumps. Shorten their lives, bind them to the network or device they were issued to, and treat any system that stores them (a support desk included) as part of your identity perimeter.

> **tip:** Defender view: alert when an admin session's IP address or ASN changes mid-session, or when an admin session appears from a new device without a fresh MFA; the authentication course's impossible-travel and new-device signals apply. Okta's System Log records session roaming events, and its 2023 advisory listed rare user agents and commercial VPN addresses as indicators.

**Quiz:** Which control would have made the stolen HAR session tokens fail when replayed from the attacker's network?
A. A stronger password policy
B. Longer session lifetimes
C. Binding admin sessions to the network (ASN) they were created on, so reuse from elsewhere forces reauthentication
D. Encrypting HAR files at rest in the support system

*Answer:* C. Binding admin sessions to the network (ASN) they were created on, so reuse from elsewhere forces reauthentication. The tokens were valid sessions; passwords were never involved. Okta's remediation was exactly session binding for admins. Encrypting files at rest would not help against an actor using a legitimate service account that can read them.

**Quiz:** Why did Okta's first log searches miss the actor's downloads?
A. Downloading from the Files tab produced a different event type from opening files inside a case, and the searches looked at case access
B. Logging was turned off
C. The actor deleted the logs
D. The support vendor refused to share logs

*Answer:* A. Downloading from the Files tab produced a different event type from opening files inside a case, and the searches looked at case access. Okta's root cause analysis says the two access paths generate different log events with different record IDs. Detection queries must cover every path to the data, not just the usual one.

## Lesson 16: The federation defender's checklist, and where to practise

Every lesson ended with a defender view. Put together, they form one map: what to protect, what to log, what to alert on, and how to respond, layer by layer. The figure walks the layers; the checklist below is the version to keep.

**Animation: Where each federation signal lives**
1. The pieces: HR feeds the IdP, users sign in there, admins configure it, and the IdP provisions and vouches for every app.
2. IdP sign-in log: who, from where, which MFA method, which app, assertion or token ID, policy result. The upstream half of every correlation.
3. IdP admin audit log: new IdPs, federation and certificate changes, MFA resets, role grants. Rare, high-impact: alert on each one.
4. App logs: SAML and OIDC logins with Issuer, NameID or sub, assertion ID, source IP, rejection reasons, and every SCIM call received.
5. The SIEM (security information and event management system) joins them: app logins with no IdP issuance, IPs that differ between IdP and app, orphan accounts.

**Protect**

- IdP signing keys in hardware or a cloud key service; IdP servers, their service accounts and admin roles as tier 0, reached only from privileged access workstations.
- Phishing-resistant MFA and short sessions for IdP administrators; dual approval for new IdPs, federated domains and signing certificates.
- SPs on maintained, patched SAML or OIDC libraries, configured strictly: signed assertions required, exact Audience and ACS URL, replay cache, no IdP-initiated login unless needed, keys only from stored metadata.
- SCIM for joiners, movers and leavers, with deactivation that also ends sessions; SCIM tokens kept in a secret store and rotated.
- Conditional access with no unexplained exclusions, plus session binding or continuous evaluation for admins.

**Detect and respond**

- Alert on every trust change: new IdP (`system.idp.lifecycle.create` in Okta), federation settings on a domain, new token-signing certificates, AD FS events 307 and 510, certificate export (1007).
- Hunt app logins with no matching IdP issuance, tokens with unusual lifetimes or no MFA claim, the same assertion ID in two places, and SAML library validation errors from one source.
- For a stolen session: revoke at the IdP **and** in each app. For a stolen key or rogue trust: regain admin control, remove the trust, rotate keys twice, update every relying party, revoke tokens, and assume the identity layer is compromised until proven otherwise.

```
title: Okta Identity Provider Created
status: test
description: Detects when a new identity provider is created for Okta.
references:
    - https://sec.okta.com/articles/2023/08/cross-tenant-impersonation-prevention-and-detection
logsource:
    product: okta
    service: okta
detection:
    selection:
        eventType: 'system.idp.lifecycle.create'
    condition: selection
falsepositives:
    - When an admin creates a new, authorised identity provider.
level: medium
```
*A real Sigma rule from the public SigmaHQ repository (shortened), written after Okta's August 2023 advisory. Rare events like this one are cheap to alert on and expensive to miss.*

**Practise legally.** Only test systems you own or have written permission to test. Good places to build these skills:

- [PortSwigger Web Security Academy: OAuth and OpenID Connect](https://portswigger.net/web-security/oauth) labs, free, which include OIDC-specific issues ([OpenID Connect topic](https://portswigger.net/web-security/oauth/openid)).
- Run your own federation lab: [Keycloak](https://www.keycloak.org/), an open-source IdP that supports SAML 2.0 and OpenID Connect, in front of a test app; capture and decode real assertions, break the SP's configuration on purpose, and watch what your logs record.
- [SAML Raider](https://github.com/CompassSecurity/SAMLRaider), a Burp Suite extension for testing SAML in your own lab, including signature wrapping and certificate tests.
- Reference: the [OWASP SAML Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SAML_Security_Cheat_Sheet.html) and [NIST SP 800-63C](https://pages.nist.gov/800-63-4/sp800-63c.html).

> **key:** Federation turns identity into a few keys and a trust list. Guard those like domain controllers, verify assertions with libraries that use only what was signed, keep sessions short and revocable, and join IdP and app logs so a login that the IdP never issued stands out.

**Quiz:** Which alert has the best ratio of value to noise in a mature federation setup?
A. Every successful SSO login
B. Every MFA prompt
C. Every SCIM group update
D. Creation of a new trusted IdP or a change to federation settings on a domain

*Answer:* D. Creation of a new trusted IdP or a change to federation settings on a domain. Trust changes are rare and decide who can mint identities for the whole organisation; Okta's 2023 advisory and Mandiant's UNC2452 guidance both recommend alerting on them. The other events are high-volume normal activity.

**Quiz:** During a suspected Golden SAML incident, which response step must come first?
A. Rotate the token-signing certificate
B. Regain administrative control of the IdP from clean machines and remove the attacker's access
C. Reset all user passwords
D. Disable SCIM

*Answer:* B. Regain administrative control of the IdP from clean machines and remove the attacker's access. Microsoft and CISA both stress that rotating keys while the attacker still controls the IdP only hands them the new key. Control first, then rotate twice, update relying parties and revoke tokens.

## Sources

- [OASIS: SAML V2.0 Technical Overview](https://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html)
- [OASIS: SAML V2.0 Core (assertions and protocols)](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf)
- [OASIS: SAML V2.0 Profiles (web browser SSO processing rules)](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf)
- [OASIS: SAML V2.0 Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf)
- [W3C: XML Signature Syntax and Processing 1.1](https://www.w3.org/TR/xmldsig-core1/)
- [Somorovsky et al.: On Breaking SAML: Be Whoever You Want to Be (USENIX Security 2012)](https://www.usenix.org/conference/usenixsecurity12/technical-sessions/presentation/somorovsky)
- [OWASP SAML Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SAML_Security_Cheat_Sheet.html)
- [GitHub Advisory GHSA-jw9c-mfg7-9rx2: ruby-saml CVE-2024-45409](https://github.com/advisories/GHSA-jw9c-mfg7-9rx2)
- [GitLab Critical Patch Release 17.3.3 (SAML authentication bypass)](https://docs.gitlab.com/releases/patches/patch-release-gitlab-17-3-3-released/)
- [ProjectDiscovery: Ruby-SAML / GitLab Authentication Bypass (CVE-2024-45409)](https://projectdiscovery.io/blog/ruby-saml-gitlab-auth-bypass)
- [GitHub Security Lab: Bypassing SAML SSO with parser differentials (2025)](https://github.blog/security/sign-in-as-anyone-bypassing-saml-sso-authentication-with-parser-differentials/)
- [CERT/CC VU#475445: SAML libraries, canonicalization and DOM traversal](https://www.kb.cert.org/vuls/id/475445)
- [NIST SP 800-63C (rev. 4): Federation and Assertions](https://pages.nist.gov/800-63-4/sp800-63c.html)
- [OpenID Connect Back-Channel Logout 1.0](https://openid.net/specs/openid-connect-backchannel-1_0.html)
- [OpenID Continuous Access Evaluation Profile 1.0](https://openid.net/specs/openid-caep-1_0-final.html)
- [RFC 7644: SCIM Protocol (with RFC 7643, Core Schema)](https://www.rfc-editor.org/rfc/rfc7644.html)
- [Microsoft Learn: Conditional Access overview](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
- [CyberArk (Shaked Reiner): Golden SAML, 2017 (archived)](https://web.archive.org/web/2024/https://www.cyberark.com/resources/threat-research-blog/golden-saml-newly-discovered-attack-technique-forges-authentication-to-cloud-apps)
- [CISA AA20-352A: APT compromise of government agencies (SolarWinds)](https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-352a)
- [MITRE ATT&CK T1606.002: Forge Web Credentials: SAML Tokens](https://attack.mitre.org/techniques/T1606/002/)
- [Sygnia: Detection and hunting of Golden SAML attack (2021)](https://www.sygnia.co/blog/detection-and-hunting-of-golden-saml-attack/)
- [Microsoft DART: Recovery from systemic identity compromises (2020)](https://www.microsoft.com/en-us/security/blog/2020/12/21/advice-for-incident-responders-on-recovery-from-systemic-identity-compromises/)
- [Okta: Support system incident root cause and remediation (Nov 2023)](https://sec.okta.com/articles/2023/11/unauthorized-access-oktas-support-case-management-system-root-cause)
- [Okta: Cross-tenant impersonation, prevention and detection (Aug 2023)](https://sec.okta.com/articles/2023/08/cross-tenant-impersonation-prevention-and-detection)
