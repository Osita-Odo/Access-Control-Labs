# Onboarding a User to Passwordless Sign-in with a Temporary Access Pass and Passkey

**Microsoft Entra ID · Temporary Access Pass (TAP) · Passkey (FIDO2) · TerraCyb Consulting lab tenant**

## Project Summary

A new user needs a first sign-in before any strong authentication method exists on the account. Sending a starter password solves this, but a password can be phished, reused or intercepted.

In this lab I configured Microsoft Entra ID so that a test user, Chuks Eze, could sign in for the first time with a time-limited, one-time Temporary Access Pass and then register a passkey for later sign-ins.

| Item | Detail |
|---|---|
| **Environment** | TerraCyb Consulting lab tenant, 11 accounts |
| **My role** | Administrator, and test user for the end-user steps |
| **Controls configured** | Security groups, TAP policy, passkey (FIDO2) policy |
| **Result** | A passkey was registered without the user entering a password |
| **Main limitation** | The account still has a password, and the passkey is synced rather than device-bound |

Credentials, personal account details, other users' names and object identifiers are redacted in the screenshots.

## Tools Used

- **Microsoft Entra admin centre:** groups, authentication method policies and user authentication methods
- **Temporary Access Pass:** time-limited passcode for the first sign-in
- **Passkey (FIDO2):** passwordless method for later sign-ins
- **My Security Info** ([https://aka.ms/mysecurityinfo](https://aka.ms/mysecurityinfo)): where the user registers the passkey
- **Google Chrome and Google Password Manager:** where the passkey was created and stored
- **Windows Hello PIN and phone screen lock:** local user verification

---

## Part 1 (Administrator): Configure the policies

**1. Create the groups.** I created two security groups, `MFA-Staff` and `MFA-Admins`, so that authentication methods could be assigned to defined groups instead of all users. Chuks is one of the nine members of `MFA-Staff`.

![New security group named MFA-Staff with nine members selected](images/01-security-group-mfa-staff.png)

**2. Review the Temporary Access Pass settings.** Under **Entra ID > Authentication methods > Policies > Temporary Access Pass > Configure**, one-time use was set to **No**. A pass could therefore be used repeatedly until it expired.

![Temporary Access Pass settings showing one-time use set to No](images/02-tap-default-settings.png)

**3. Require one-time use.** I changed **Require one-time use** to **Yes** and kept the default lifetime of one hour. A pass that is intercepted after it has been used cannot be used again.

![Temporary Access Pass settings with Require one-time use set to Yes](images/03-tap-one-time-use-required.png)

**4. Review the passkey profile.** The default profile allows both **device-bound** and **synced** passkeys and does not enforce attestation. This setting determines which type of passkey the user can register in Part 4.

![Default passkey profile with attestation not enforced and device-bound and synced passkeys allowed](images/04-passkey-profile.png)

**5. Confirm the final policy.** Passkey (FIDO2) and Temporary Access Pass are enabled for the two groups. The other listed methods, including SMS, voice call and email OTP, are disabled.

![Authentication method policies with only Passkey and Temporary Access Pass enabled, each for two groups](images/05-authentication-method-policies.png)

---

## Part 2 (Administrator): Issue the Temporary Access Pass

**1. Select the user.** Go to **Entra ID > Users > All users** and select the user's name, not the checkbox beside it.

![Users list with Chuks Eze highlighted and other users redacted](images/06-select-user.png)

**2. Open Authentication methods.** The overview page also shows the user principal name that Chuks needs to sign in.

![Chuks Eze overview page with Authentication methods highlighted](images/07-user-overview.png)

**3. Select Add authentication method.** The account has no usable authentication methods at this point.

![Authentication methods page with no usable methods and Add authentication method highlighted](images/08-add-authentication-method.png)

**4. Choose Temporary Access Pass.**

![Method list with Temporary Access Pass highlighted](images/09-choose-temporary-access-pass.png)

**5. Set the duration to one hour and select Add.** The one-time use option is greyed out because the policy from Part 1 enforces it.

![Activation duration of one hour with the one-time use option greyed out](images/10-set-pass-duration.png)

**6. Give the pass to the user.** The pass is valid from 17:03 to 18:03.

![Temporary Access Pass details with the pass redacted and the validity period highlighted](images/11-temporary-access-pass-created.png)

> **In production:** verify the user's identity first, for example on a video call or in person. Send the pass through a different channel from the username, and never store it in a ticket or email thread.

---

## Part 3 (User): Sign in with the pass

**1. Enter the user principal name** at [https://aka.ms/mysecurityinfo](https://aka.ms/mysecurityinfo).

![Microsoft sign-in page with the user principal name entered](images/12-user-enters-upn.png)

**2. Enter the Temporary Access Pass.**

![Temporary Access Pass prompt with the pass redacted](images/13-user-enters-pass.png)

**3. Decline the browser prompts.** Chrome offered to save the pass as a password. Select **Never**, and select **No** when asked to stay signed in.

![Chrome offering to save the pass, next to the Stay signed in prompt](images/14-browser-offers-to-save-pass.png)

**4. Open Security info.** Only a password is registered.

![Security info page listing only a password](images/15-security-info-first-session.png)

### Issue encountered: a second pass was needed

The first pass had already been used, but the passkey was not yet registered. A one-time pass cannot be used again, so I issued a second one. The second pass expires at 18:32:34, while the first expired at 18:03:21.

![Security info page showing a second Temporary Access Pass that expires at 18:32:34](images/16-security-info-second-pass.png)

Microsoft requires a passwordless method to be registered within **10 minutes** of signing in with a one-time pass. The user should therefore have the device ready before signing in.

---

## Part 4 (User): Register the passkey

**1. Select Add sign-in method, then Passkey.**

![Add a sign-in method dialog with Passkey highlighted](images/17-choose-passkey.png)

**2. Select Next to create the passkey.**

![Prompt to sign in faster with face, fingerprint or PIN](images/18-create-passkey-prompt.png)

**3. Choose where to save it.** Chrome offered Google Password Manager. **Save another way** opens other options, such as Windows Hello or a security key.

![Chrome offering to save the passkey to Google Password Manager, with the account redacted](images/19-save-to-google-password-manager.png)

**4. Confirm with the phone screen lock.** Google asks for this before giving access to the encrypted passkey store.

![Google screen lock prompt with the account and device redacted](images/20-confirm-device-screen-lock.png)

**5. Name the passkey.**

![Passkey being named Chucks work account](images/21-name-passkey.png)

**6. Check the result.** Security info now lists **Passkey (Synced), Google Password Manager**.

![Passkey created message with Passkey (Synced), Google Password Manager highlighted](images/22-passkey-created-synced.png)

---

## Part 5 (User): Sign in with the passkey

**1. Select "Use your face, fingerprint, PIN, or security key instead".** Microsoft still asks for a password first because the account has one.

![Password prompt with the passkey sign-in option highlighted](images/23-sign-in-with-passkey.png)

**2. Enter the Windows Hello PIN.** The PIN confirms the user locally and allows the passkey to be used. It is not the passkey itself and is not sent to Microsoft.

![Windows Security prompt asking for the PIN](images/24-windows-hello-pin.png)

---

## Security Considerations

| Finding | Risk | Recommended control |
|---|---|---|
| The account still has a password | The password can still be attacked | Conditional Access policy requiring phishing-resistant MFA |
| The passkey is synced through a personal Google account | The organisation does not control where a work credential is stored | Separate passkey profile that enforces attestation and allows only device-bound passkeys, starting with administrators |
| The work was done as Global Administrator | More privilege than the task needs | Authentication Administrator to issue passes to standard users, and Authentication Policy Administrator to change the policies |
| Passkey is the only lasting method enabled in the policy | A user who loses access to it depends on an administrator | Register a second passkey and document a recovery process that includes identity checks |

## Lessons Learnt

- **Check the policy before issuing a pass.** One-time use was not required until I changed the setting.
- **Passwordless is not the same as password-free.** Adding a passkey does not remove or block the existing password.
- **Where a passkey is stored matters.** The default profile allowed a work passkey to be saved in a personal Google account.
- **Timing affects onboarding.** A one-time pass leaves little room for delay, so the user needs clear instructions in advance.

## Next Steps

1. Require phishing-resistant MFA for a test group with Conditional Access, and confirm that a password sign-in is blocked.
2. Create a device-bound passkey profile for `MFA-Admins`.
3. Repeat the administrator steps with the least-privileged roles.

## References

- [Microsoft Learn: Configure a Temporary Access Pass](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-temporary-access-pass)
- [Microsoft Learn: Enable passkeys (FIDO2)](https://learn.microsoft.com/en-ie/Entra/Identity/Authentication/how-to-enable-passkey-fido2)
- [Microsoft Learn: Synced passkeys](https://learn.microsoft.com/en-ie/Entra/Identity/Authentication/how-to-synced-passkeys)
