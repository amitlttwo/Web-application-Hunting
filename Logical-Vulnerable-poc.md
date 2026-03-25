## Title
Clock Skew Vulnerability Leading to Trial Expiration Bypass

## Summary
The application enforces trial-period restrictions based on the client’s local system time instead of validating expiration against a trusted server-side time source. Because the client device clock is fully under user control, an attacker can manually change the system date to a time before the trial expiry and regain access to premium features that should no longer be available. This allows repeated extension of the free trial without payment and breaks the integrity of the application’s subscription enforcement logic.

## Severity
Medium

## CVSS Score v3.1
5.3 (Medium)

## Vector: 
CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:N

## Description
A clock skew vulnerability exists because the application appears to rely on the client-side system clock for making security-sensitive decisions related to trial expiration. After the 14-day free trial ended, the application correctly blocked access to premium functionality and prompted the user to upgrade. However, by manually changing the operating system date to an earlier point in time and reloading the application, the expired trial state was reversed and premium access was restored. This behavior demonstrates that the application does not validate trial status using a trusted server-controlled timestamp. Since client-side time is user-manipulable, any enforcement based on it can be bypassed with minimal effort. As a result, users can continue accessing paid features beyond the intended trial duration without authorization or payment.

## Proof of Concept / Steps to Reproduce

1. Register a new account on the target application and activate the default 14-day free trial.
2. Use the premium features until the trial period expires.
3. After expiry, log in and attempt to access a feature that is available only under the paid or advanced plan.
4. Observe that the application blocks the action and displays a message indicating that the trial has ended.
5. On the local machine, open the operating system date and time settings.
6. Disable automatic time synchronization.
7. Manually change the system date to a point before the original trial expiration date.
8. Return to the application and reload the page or sign in again.
9. Observe that the application now shows remaining trial days or allows access to premium functionality again.
10. Attempt to use the previously blocked premium feature and verify that it works successfully.

## Impact
This issue allows an attacker to bypass trial-period enforcement and continue using premium or paid features without purchasing a subscription. Because the application trusts a user-controlled time source, entitlement decisions can be manipulated repeatedly, enabling indefinite extension of the trial period. In a subscription-based environment, this directly affects business logic, weakens access control over paid functionality, and may lead to revenue loss. At scale, the weakness could be abused by multiple users to systematically avoid payment while still benefiting from premium services.

## Mitigation
All time-based security and business decisions should be enforced exclusively on the server side using a trusted and authoritative time source. Trial start dates, expiration dates, and entitlement states should be stored and evaluated using server-generated timestamps rather than any value derived from the client environment. Server clocks should be synchronized through a reliable time service such as NTP to ensure consistency across systems. The client may display time-related information for usability purposes, but it must never be treated as the source of truth for access-control or billing logic. Additionally, the back end should revalidate subscription and trial status on every sensitive request to prevent client-side manipulation from affecting authorization decisions.

## Recommendation
The application should be redesigned so that trial validation is performed entirely on the back end. A fixed server-side expiration timestamp should be assigned at the time of registration, stored securely, and checked whenever the user attempts to access restricted functionality. Any client-side logic related to trial countdowns should be treated as cosmetic only. It is also recommended to review other features that depend on time, such as session expiry, token validation, license checks, or rate limiting, to ensure that none of them rely on client-controlled timestamps. Additional logging and alerting should be introduced to detect suspicious entitlement resets or abnormal trial extensions that may indicate exploitation attempts.
