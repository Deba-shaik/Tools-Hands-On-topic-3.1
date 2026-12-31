# Topic 3 - Twilio Integration with n8n (Secure v2)
**Reassessment evidence | 31 December 2026**

## 1. Overview
Five n8n workflows implement outbound SMS, inbound SMS, outbound voice calls, an IVR handler and call-status callbacks. This revision addresses the original assessment feedback: secret handling, inline workflow documentation and callback signature validation.

The supplied evidence records successful free Twilio REST API tests and signed synthetic webhook requests. It does not represent a successful live end-to-end call or SMS delivery on the current account.

## 2. Workflow inventory

| ID | Workflow | Trigger / purpose |
|---|---|---|
| WF-01 | Twilio Outbound SMS - Secure v2 | Manual trigger; sends a form-encoded request to Messages.json |
| WF-02 | Twilio Inbound SMS - Secure v2 | POST webhook; authenticates SMS callbacks and returns TwiML |
| WF-03 | Twilio Outbound Voice - Secure v2 | Manual trigger; sends a request to Calls.json with IVR and status URLs |
| WF-04 | Twilio IVR Handler - Secure v2 | POST webhook; authenticates voice callbacks and prepares IVR TwiML |
| WF-05 | Twilio Call Status - Secure v2 | POST webhook; authenticates call-status callbacks and validates event fields |

The revised JSON design includes two sticky notes in each workflow: setup/security and validation. Canvas evidence is included for WF-02 and WF-04. Export all five current workflows from n8n for final submission.

## 3. Secure credential setup

- **Twilio REST API** (HTTP Basic Auth): used by WF-01 and WF-03. During free API tests, the username is the Twilio **Test Account SID**, and the password is the corresponding **Test Auth Token**.
- **Twilio Webhook HMAC** (Crypto credential): used by WF-02, WF-04 and WF-05. The Hmac Secret is the current primary **live Auth Token** for the Twilio account whose callbacks are being verified.
- **Postman Local Vault**: stores the live token under `TWILIO_AUTH_TOKEN` for signed synthetic request generation; no token appears in the pre-request script.
- For real deployments, create a separately named live Basic Auth credential and select it only after authorized sender and recipient configuration. Restrict outbound credential domains to the Twilio API where supported.
- Rotate any Auth Token exposed by the earlier submission; update all affected credentials and verify again. Rotation is recommended but was not independently evidenced.

Keep tokens out of workflow JSON, Code nodes, screenshots and video. Review execution retention because callback bodies and computed signatures may appear in intermediate node data.

## 4. Production webhook configuration

Publish WF-02, WF-04 and WF-05. Use the production URL, not the temporary test listener.

| Workflow | Method | Path |
|---|---|---|
| WF-02 | POST | /webhook/topic3-twilio-sms-v2 |
| WF-04 | POST | /webhook/topic3-twilio-ivr-v2 |
| WF-05 | POST | /webhook/topic3-twilio-status-v2 |

Configured server: `https://n8n.tayanasolutions.com`.

Signature verification flow:
1. Prepare the canonical input (exact configured public HTTPS URL plus alphabetically sorted form fields).
2. Compute HMAC-SHA1 with the Crypto credential, encoded as Base64.
3. Compare the digest against the X-Twilio-Signature request header.
4. Process only verified events; respond to unauthorized requests with 403. Verifier configuration errors are designed to fail closed (503 when caught).
5. Return the appropriate response via Respond to Twilio.

The implementation is scoped to form-encoded POST callbacks without a query string. Do not modify the URL, add query strings or bypass signature validation.

## 5. Reproduce the free validation

**WF-01 and WF-03:** use matching Test Account SID in the payload and Basic Auth, test Auth Token in the credential, From = `+15005550006`, and a valid E.164 To number. The current test body is `Topic 3 - Twilio SMS API validation successful`. For WF-03 retain the WF-04 URL and WF-05 status callback URL. Execute the whole workflow and inspect the output. Test mode creates simulated API resources; no real SMS or call is delivered.

**WF-02, WF-04 and WF-05:** use the production POST URL and x-www-form-urlencoded body in Postman Desktop Agent. A pre-request script retrieves the live Auth Token from Local Vault, concatenates the exact URL and sorted enabled fields, computes HMAC-SHA1/Base64, and adds X-Twilio-Signature. For an unsigned negative test, disable signing and remove that header. Never print or share tokens or signatures.

Example synthetic bodies (not genuine Twilio events):

| Workflow | Form fields |
|---|---|
| WF-02 | From, To, Body, MessageSid |
| WF-04 | From, To, CallSid, CallStatus, Digits (1 tested; 2 and invalid/no-input cases remain to demonstrate) |
| WF-05 | From, To, CallSid, CallStatus=completed, SequenceNumber=3, CallDuration=25 |

## 6. Test results

| Test | Observed result | Status |
|---|---|---|
| WF-01 outbound SMS | Message SID, queued, error_code/error_message null | PASS - test API |
| WF-02 unsigned callback | HTTP 403, missing or invalid signature | PASS |
| WF-02 signed synthetic SMS | HTTP 200, empty TwiML Response, verified=true | PASS |
| WF-03 outbound voice | Call SID, queued | PASS - test API |
| WF-04 unsigned callback | verified=false, status=403 in verifier output | PASS - node evidence |
| WF-04 signed synthetic digits=1 | verified=true, status=200 in verifier output | PASS - signature only |
| WF-05 unsigned callback | HTTP 403; verifier rejected | PASS |
| WF-05 signed synthetic completed event | verified=true, status=200 in verifier output | PASS - signature only |

A green n8n execution alone does not establish successful authentication. Inspect the verifier's fields and, where shown, the actual HTTP response. Refer to the accompanying evidence PDF.

## 7. Remaining live deployment checks

The current trial account showed no active Twilio phone numbers. Free test credentials cannot deliver real SMS, place calls, execute IVR TwiML or generate genuine voice callbacks. A previously hardcoded token was flagged; do not treat its removal as evidence that rotation occurred.

Before claiming production readiness:
- Provision or obtain authorized access to an SMS/voice-enabled number and configure permitted destinations and geographic permissions.
- Use a separately configured live REST credential and live Account SID; update the Crypto credential to the matching current live Auth Token.
- Configure number inbound messaging and voice webhooks, publish the n8n workflows and verify real SMS delivery in Twilio logs.
- Place an authorized live call; capture the initial IVR menu and digits 1/2/invalid routing, including actual TwiML and matching execution records. Current branches announce Sales or Support; they do not transfer to live staff.
- Capture genuine signed callback events and correlate call status, sequence and CallSid in n8n and Twilio logs.
- Verify tampered signatures, content-type rejection, configuration failure and event deduplication/replay protection. Durable deduplication is not implemented in these demo handlers.

## 8. Submission checklist

- Five current exported workflow JSON files (one per workflow)
- This README and evidence PDF
- A short demonstration video showing credential references (not secret values), sticky notes, signed/unsigned verification and both successful test API responses
- A clear statement of test-mode and live-validation boundaries

## References
- Twilio test credentials: https://www.twilio.com/docs/iam/test-credentials
- Twilio webhook security: https://www.twilio.com/docs/usage/webhooks/webhooks-security
- Twilio Gather: https://www.twilio.com/docs/voice/twiml/gather
- n8n Crypto credential: https://docs.n8n.io/integrations/builtin/credentials/crypto/
