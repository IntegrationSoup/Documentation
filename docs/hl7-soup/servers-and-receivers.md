# Servers, senders, and receivers

Use these to test: ask a FHIR server what it has, send it a record and read its answer, or be the receiver and see what another program sends.

| Version | What you work with |
| --- | --- |
| **Online** | A practice server and practice receivers inside the page. They check and answer the way real ones do, and nothing leaves your computer. |
| **HL7 Soup Desktop** | The practice ones, and real ones. |
| **Integration Soup** | The practice ones, and real ones for administrators. |

For connections that run by themselves all day, use [Integration Soup](../integration-workflows/index.md). A receiver in HL7 Soup works for as long as its window is open.

## Add a FHIR server

*HL7 Soup Inferno, installed.*

1. Open the **Servers** tab and choose **Add a server…**
2. Enter the **Address**, for example `https://fhir.example.org/r4`. The window asks the server what it is, and shows its name, its FHIR release, and how many kinds of records it has.
3. Choose the **Sign-in**. See the table below.
4. Choose **Try it**. It asks for one patient and says what came back, in plain words.
5. Choose **Save**.

| Sign-in | What you enter |
| --- | --- |
| **Not needed** | Nothing |
| **User and password** | The user name and the password |
| **A token** | The token. It goes out as `Authorization: Bearer` with every request. |
| **A key in a header line** | The name of the header line, such as `X-Api-Key`, and the key |
| **Client ID and secret, as in OAuth and SMART** | The address that gives out tokens, the client ID, and the secret. When the server says where its tokens come from, the address is filled in for you. |
| **Client ID and signed key, as in SMART Backend Services** | The address that gives out tokens and the client ID. HL7 Soup makes the key. |

Under **More** you can set how long to wait, a client certificate, and header lines of your own.

### Sign in with SMART Backend Services

Many services give you a client ID only after they have your public key. So save first, and add the ID later:

1. Choose **Client ID and signed key, as in SMART Backend Services**, and leave **Client ID** empty.
2. Choose **Save**. HL7 Soup makes a key. The private half stays on your side and is never shown.
3. Choose **Copy the public key** for a key set (JWKS), or **Copy it as a certificate** for a certificate (PEM), and register it with the other side.
4. When you have the client ID, choose **Change…**, enter it, and choose **Save**.

If you have a key of your own, choose **Use a key that I have**.

### How passwords and keys are kept

Passwords, tokens, and private keys are kept encrypted by the server part of HL7 Soup. No window shows them again. If you change a connection so that it goes to another server, you have to enter its password or token again, so that it can't end up somewhere else by mistake.

## Ask a FHIR server

*HL7 Soup Inferno.*

1. In **Servers**, pick the server.
2. Under **Find**, pick what you are looking for and add tests, for example *patients where name starts with miller*. **and…** adds another test. **also bring…** gets related records in the same answer, such as the patients' results.
3. Choose **Get**.

The request is shown as it goes out. If you know FHIR's search, type your own.

Each answer is explained in plain words. A button below it opens the records in a tab, like a file. **Next page** and **Get all pages** go on when there are more.

### Get everything with a bulk export

Pick **a bulk export** under **Find**. Choose whose records you want (all patients, a group, or everything), the kinds of records, and from when on. The server prepares the files, which can take a while. When they have arrived, open them together in one tab, or save them. If you close the window in the meantime, **Get its files** goes on later.

## Send to a FHIR server

*HL7 Soup Inferno.*

Select a record. Under **Send** in the **Servers** tab, choose:

| Button | What it does |
| --- | --- |
| **Only check it** | Asks the server to check the record. Nothing is stored. |
| **Save as new** | Adds the record. The server gives it an ID. |
| **Update** | Replaces the record that has the same ID on the server. |
| **Delete it there** | Deletes it on the server. Your file stays as it is. |
| **Send the whole bundle** | Sends everything in the file as one transaction: all of it is stored, or nothing. |
| **Send all** | Sends every record of a file that is not a bundle, together or one by one. |

HL7 Soup Inferno sends FHIR R4.

[![A whole visit, sent to the practice server, and the answer in plain English](images/fhir-viewer-send.webp)](images/fhir-viewer-send.webp)

## Receive FHIR

*HL7 Soup Inferno.* The receiver answers like a FHIR server, so an app that you are testing can send to it, and ask it for records.

1. Open the **Receivers** tab and choose **New receiver…**
2. Enter a **Port**. The box shows the address that others send to.
3. Under **Who may send**, choose whether only programs on the same computer may send, or **Other computers too**. A firewall on the computer may have to let the port through.
4. If senders have to identify themselves, enter a **Token**. If the sender is an app that runs in a browser, enter where it comes from under **Web app**.
5. Choose **Save and start**.

**How it answers** decides what senders get back:

- **Checks first, refuses mistakes** is how a careful system behaves. The sender gets the reasons.
- **Takes everything** shows what an app really sends.
- **Turns everything away** tests what an app does when it is told no.

**What arrived** lists every request with its answer. **Look** shows both as they went over the line. **Open** opens what came in a tab.

To give apps something to ask for, choose **Fill it with the open file**, or start with the made-up clinic.

## Send a document

*HL7 Soup on Record.* In the **Senders** tab, choose **New sender…** and pick how the document goes out:

| Sends | Use it for |
| --- | --- |
| **HL7 v2 message over TCP (MLLP)** | Interface engines and hospital systems. The document goes inside an MDM message, which is made for documents, or an ORU message, which is made for results. |
| **The document itself, over HTTP** | A web service that takes the XML as it is |
| **A file in a form, over HTTP** | A web page or service that takes an upload |
| **A FHIR record, to a FHIR server** | A FHIR server. It is asked for the patient first, and then gets the document as a DocumentReference. |
| **HL7 v2 message over HTTP** | Systems that take HL7 v2 over HTTP |
| **The document itself, over TCP (MLLP)** | Systems that take the document over MLLP without a message around it |

Then choose **Send it**. **What goes out** shows the message or request before you send it, and **Look at it in HL7 Soup** opens an HL7 v2 message there. Under **Names in the message** you set MSH-3 to MSH-6.

[![A discharge summary on its way in an HL7 v2 message](images/cda-viewer-send.webp)](images/cda-viewer-send.webp)

## Receive documents

*HL7 Soup on Record.* In the **Receivers** tab, choose **New receiver…** and what it takes:

- **HL7 v2 messages over TCP (MLLP)**: messages such as MDM and ORU with a document inside, and documents by themselves.
- **Files over HTTP**: documents by themselves, in a form, in a FHIR record, or in an HL7 v2 message.

The rest works as described in [Receive FHIR](#receive-fhir). An HL7 v2 message gets an HL7 v2 answer: an ACK that says what was wrong, if something was.

## Good to know

- A receiver answers only programs on its own computer until you open it to others. With Integration Soup, that computer is the server.
- A receiver stops a minute after its window is closed. Nothing that arrives is kept on the server; it is in the window, and you decide what to save.
- One message can have 256 MB over HTTP and 64 MB over TCP. A file that you open can have 500 MB.
- With Integration Soup, every administrator sees the connections that one of them has added.

HL7, CDA and FHIR are registered trademarks of Health Level Seven International. Their use here does not constitute endorsement by HL7.
