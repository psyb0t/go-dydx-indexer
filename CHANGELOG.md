# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.3.3, 2026-12-22

- Added the optional `TurnstileToken` field to `SignInRequest`, sent as `turnstileToken`. The API checks it for the EMAIL signin method, and each token works for one request.
- Added the optional `TurnstileToken` field to `TurnkeyOtpInitRequest`, sent as `turnstileToken`.

## v0.3.2, 2026-12-18

- Added the Turnkey email OTP endpoints `POST /turnkey/otp/init`, `POST /turnkey/otp/verify` and `POST /turnkey/otp/login`.
- Added the client methods `(*Client).InitOtp`, `InitOtpWithBody`, `VerifyOtp`, `VerifyOtpWithBody`, `OtpLogin` and `OtpLoginWithBody`, with the matching `ClientInterface` methods.
- Added the `(*ClientWithResponses)` methods `InitOtpWithResponse`, `InitOtpWithBodyWithResponse`, `VerifyOtpWithResponse`, `VerifyOtpWithBodyWithResponse`, `OtpLoginWithResponse` and `OtpLoginWithBodyWithResponse`, with the matching `ClientWithResponsesInterface` methods.
- Added the request builders `NewInitOtpRequest`, `NewVerifyOtpRequest`, `NewOtpLoginRequest` and their `WithBody` variants, the parsers `ParseInitOtpResponse`, `ParseVerifyOtpResponse` and `ParseOtpLoginResponse`, and the response types `InitOtpResponse`, `VerifyOtpResponse` and `OtpLoginResponse`.
- Added the model types `TurnkeyOtpInitRequest`, `TurnkeyOtpInitResponse`, `TurnkeyOtpVerifyRequest`, `TurnkeyOtpVerifyResponse`, `TurnkeyOtpLoginRequest`, `TurnkeyOtpLoginResponse` and `TurnkeyClientSignature`, plus the `TurnkeyClientSignatureScheme` enum with `TurnkeyClientSignatureSchemeCLIENTSIGNATURESCHEMEAPIP256`.
- Added the body aliases `InitOtpJSONRequestBody`, `VerifyOtpJSONRequestBody` and `OtpLoginJSONRequestBody`.
- Types that implement `ClientInterface` or `ClientWithResponsesInterface`, such as mocks, need the new methods to keep compiling.

## v0.3.1, 2026-12-11

- Raised the minimum Go version in `go.mod` and the development image from 1.26.11 to 1.26.12, which fixes the `net/http` vulnerabilities GO-2026-7052, GO-2026-7051 and GO-2026-7049 found by govulncheck. The agent skill setup reference states the new version.

## v0.3.0, 2026-11-24

- Changed `(*Client).GetDepositPolicy`, `(*ClientWithResponses).GetDepositPolicyWithResponse`, their `ClientInterface` and `ClientWithResponsesInterface` methods, and `NewGetDepositPolicyRequest`: they now take a `*GetDepositPolicyParams` argument before the request editors. Existing callers must pass it, or `nil`.
- Added `GetDepositPolicyParams` with a required `InjectiveAddress` field, sent as the `injectiveAddress` query parameter.
- Added the `InjectiveAddress` field to `SubmitDepositPolicyRequest`, sent as `injectiveAddress` in the JSON body.
- Updated the doc comments for `GetDepositPolicy` and `SubmitDepositPolicy`: approvals now permit bridging to `injectiveAddress` only.

## v0.2.0, 2026-11-23

- Added the `GET /turnkey/depositPolicy/{dydxAddress}` endpoint with `Client.GetDepositPolicy` and `ClientWithResponses.GetDepositPolicyWithResponse`.
- Added the `POST /turnkey/depositPolicy` endpoint with `Client.SubmitDepositPolicy`, `Client.SubmitDepositPolicyWithBody`, `ClientWithResponses.SubmitDepositPolicyWithResponse` and `ClientWithResponses.SubmitDepositPolicyWithBodyWithResponse`.
- Added the request builders `NewGetDepositPolicyRequest`, `NewSubmitDepositPolicyRequest` and `NewSubmitDepositPolicyRequestWithBody`, the parsers `ParseGetDepositPolicyResponse` and `ParseSubmitDepositPolicyResponse2`, and the response types `GetDepositPolicyResponse`, `SubmitDepositPolicyResponse` and `SubmitDepositPolicyResponse2`.
- Added the models `DepositPolicyResponse`, `DepositPolicyEvmApproval`, `DepositPolicyTypedData`, `DepositPolicyTurnkeyPolicy`, `DepositPolicySignature`, `SubmitDepositPolicyRequest` and `SubmitDepositPolicyJSONRequestBody`.
- Added `DepositPolicyStatus` with the values `DepositPolicyStatusACTIONREQUIRED`, `DepositPolicyStatusUNAVAILABLE` and `DepositPolicyStatusUPTODATE`, and `DepositPolicyTurnkeyPolicyEffect` with the value `DepositPolicyTurnkeyPolicyEffectEFFECTALLOW`.
- `ClientInterface` and `ClientWithResponsesInterface` gained the new methods, so custom implementations or mocks of these interfaces must add them.

## v0.1.4, 2026-11-19

- Added the `/gasSponsorship` endpoint (spec version v1.0.0) with `Client.RequestSponsorship` and `Client.RequestSponsorshipWithBody`, and `ClientWithResponses.RequestSponsorshipWithResponse` and `ClientWithResponses.RequestSponsorshipWithBodyWithResponse`.
- Added the request builders `NewRequestSponsorshipRequest` and `NewRequestSponsorshipRequestWithBody`, the parser `ParseRequestSponsorshipResponse`, and the types `RequestSponsorshipResponse` and `RequestSponsorshipJSONRequestBody`.
- Added the models `GasSponsorshipRequestBody` (`Address`, `InjectiveAddress`) and `GasSponsorshipGrant`, with `GasSponsorshipGrantStatus` and its values `GasSponsorshipGrantStatusPENDING` and `GasSponsorshipGrantStatusCONFIRMED`.
- `ClientInterface` and `ClientWithResponsesInterface` gained the new methods, so custom implementations or mocks of these interfaces must add them.
- Raised the minimum Go version in `go.mod` and the development image from 1.26.10 to 1.26.11, which fixes the `net/http` vulnerability GO-2026-6859 found by govulncheck. The agent skill setup reference states the new version.

## v0.1.3, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.2, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.
- The issue-pull workflow runs at hours derived from the repository name instead of the same four hours as every other repository.

## v0.1.1, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.0, 2026-10-17

- Added `dydxindexer`, a REST client generated with oapi-codegen from the dYdX v4 Indexer OpenAPI document (Indexer API, spec version v1.0.0, OpenAPI 3.0.0, from `indexer/services/comlink/public/swagger.json` in dydxprotocol/v4-chain). It covers all 49 paths: addresses and subaccounts, affiliates, asset and perpetual positions, candles, compliance screening, fills, funding, historical PnL, orderbooks, orders, perpetual markets, rewards, sparklines, trades, transfers, Turnkey sign-in and vaults.
- Number fields are `float64` instead of oapi-codegen's default `float32`.
- `make generate` downloads the current spec, renames the two operation IDs the spec uses twice (`GetAffiliateAddress`, `GetComplianceScreen`), and regenerates the client. The spec is not committed.
- Added the `go-dydx-indexer` agent skill. Install it with `claude plugin install go-dydx-indexer@psyb0t` (Claude Code), `codex plugin add go-dydx-indexer@psyb0t` (Codex) or `openclaw skills install @psyb0t/go-dydx-indexer` (ClawHub).
- Licensed under AGPL-3.0, because the generated code derives from dYdX's AGPL-3.0 specification. dYdX's license, with its additional terms, is in `LICENSE.dydx`, and `NOTICE` describes what the pipeline changes.
