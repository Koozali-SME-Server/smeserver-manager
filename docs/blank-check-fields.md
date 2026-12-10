# SrvMngr — Client-side Blank-check Field Inventory

**Status:** Identification / analysis complete. No code changes made.
**Purpose:** Identify every form field that the server rejects when submitted blank/whitespace-only,
so we can add client-side regex validation **before** submission (better UX, fewer round-trips).

## How to read this document

- Each row is a **form field** worth blank-checking.
- "Blank behavior" states what the controller does when the field is empty/whitespace-only.
- "Error key / message" is the translation-catalog key and its English text.
- "Suggested regex" is what you'd use client-side. `/^\s*$/` rejects empty *and* whitespace-only;
  where the server has a stricter format check, the fuller regex is given instead.
- Fields where blank is allowed (optional) are listed as **skip** and are not in the tables.

> **Note on catalogs:** error messages live in `.lex` files
> (e.g. `lib/SrvMngr/I18N/Modules/Portforwarding/portforwarding_en.lex`),
> not `.po` files — no `.po`/`.mo` files exist in this repository snapshot.
> Keys quoted below are from the `.lex` catalogs.

---

## Standard blank-guard regex

For most free-text fields, this is the default client-side check:

```
/^\s*$/
```

Match = reject (blank or whitespace-only). Where the server enforces a stricter format
(IP, hostname, account name…), use the fuller regex shown in the row instead.

---

## Field inventory by module

### Login — `Login.pm` / `login.html.ep`

| Field | Type | Controller action | Blank behavior | Error key / message | Suggested regex |
|---|---|---|---|---|---|
| `Username` | text | `login` (POST) | regex fails; also records failed login attempt | `use_INVALID_DATA` — "Invalid input data, Try again" | `/^[a-z][\-_.a-z0-9]*$/` |
| `Username` | text | `mail_rescue` (RESET flow) | regex fails | `use_ERR_NAME` — "Enter a valid account name" | `/^[a-z][\-_.a-z0-9]*$/` |
| `Password` | password | `login` (POST) | regex fails | `use_INVALID_DATA` — "Invalid input data, Try again" | `/^[ -~]+$/` |

### Backup — `Backup.pm` / `back_tape_configure.html.ep`, `back_workstn_configure1.html.ep`

| Field | Type | Controller action | Blank behavior | Error key / message | Suggested regex |
|---|---|---|---|---|---|
| `BackupHour` | text | `do_update` (tape_configure) | blank → `0`, fails `0 < 1` | `bac_ERR_INVALID_HOUR` | `/^\s*\d{1,2}\s*$/` |
| `ReminderHour` | text | `do_update` (tape_configure) | blank → `0`, fails range | `bac_ERR_INVALID_REMINDER_HOUR` | `/^\s*\d{1,2}\s*$/` |
| `BackupwkStation` | text | `updateWorkstnBackupConfig` (workstn_configure1) | `if ($backupwkStation eq "")` → error | `bac_ERR_INVALID_WORKSTN` | `/^\s*\S+\s*$/` |
| `BackupwkFolder` | text | `updateWorkstnBackupConfig` | `if ($backupwkFolder eq '')` → error | `bac_ERR_INVALID_FOLDER` | `/^\s*\S+\s*$/` |
| `BackupwkLogin` | text | `updateWorkstnBackupConfig` | error when cifs + blank | `bac_ERR_INVALID_LOGIN` | `/^\s*\S+\s*$/` |
| `BackupwkPassword` | password | `updateWorkstnBackupConfig` | error when cifs + blank | `bac_ERR_INVALID_PASSWORD` | `/^\s*\S+\s*$/` |
| `SetsNumber` | text | `updateWorkstnBackupConfig` | blank → `0`, fails `> 0` | `bac_ERR_INVALID_SETS_NUMBERFOLDER` | `/^\s*\d+\s*$/` |
| `Filesinset` | text | `updateWorkstnBackupConfig` | blank → `0`, fails `> 0` | `bac_ERR_INVALID_FILES_IN_SET_NUMBER` | `/^\s*\d+\s*$/` |
| `Backupset` | select | `startWorkstnVerify` (workstn_verify1) | empty selection → error | "Please select a backup archive." | `/\S/` |
| `Backupset` | select | `startWorkstnRestore` (workstn_restore) | empty selection → error | "Missing backup selection." | `/\S/` |

**Skip (optional):** `BackupMin`, `ReminderMin`, `BackupwkHour`, `BackupwkMin`,
`BackupwkTimeout` (defaults to 24), `Compression`, `Filterexp`, `Seldatebefore`, `Restorefiles`.

### Datetime — `Datetime.pm` / `datetime.html.ep`

| Field | Type | Controller action | Blank behavior | Error key / message | Suggested regex |
|---|---|---|---|---|---|
| `ntpserver` | text (already `required` + `pattern`) | `do_update` → `update_ntpserver`; AJAX `do_testntp` | blank → error | `dat_INVALID_NTP_SERVER` | `^([a-zA-Z0-9][a-zA-Z0-9\.\-]{0,253}[a-zA-Z0-9]|(\d{1,3}\.){3}\d{1,3})$` |
| `day` | text (already `required` + `pattern`) | `do_update` → `validate_change_datetime` | blank → "Invalid date" | `dat_Invalid_date` | `^(0[1-9]|[12][0-9]|3[01])$` |

**Skip:** `year`/`month`/`hour` are selects; `minute`/`second` reset to `0` when blank.

### Directory — `Directory.pm` / `directory.html.ep` (all required)

| Field | Type | Controller action | Blank behavior | Error key / message | Suggested regex |
|---|---|---|---|---|---|
| `department` | text | `do_update` | `validate_NonEmptyString` fails | `dir_DEPARTMENT` : `STRING_VALIDATION` | `/^[\w][\w\s\-\'`.,\]*$/` (blank: `\S+`) |
| `company` | text | `do_update` | `validate_NonEmptyString` fails | `dir_COMPANY` : `STRING_VALIDATION` | same |
| `street` | text | `do_update` | `validate_NonEmptyString` fails | `dir_STREET` : `STRING_VALIDATION` | same |
| `city` | text | `do_update` | `validate_NonEmptyString` fails | `dir_CITY` : `STRING_VALIDATION` | same |
| `phonenumber` | tel | `do_update` | `validate_Phone` fails | `dir_PHONENUMBER` : `PHONE_VALIDATION` | `\S+` (full phone regex in `SrvMngr.pm`) |

`STRING_VALIDATION` (General): "String should start with a unicode character, could then contains
unicode characters, hyphens, periods, underscores, single quote, backtick, comma or space. It can not be empty."

### Workgroup — `Workgroup.pm` / `workgroup.html.ep`

| Field | Type | Controller action | Blank behavior | Error key / message | Suggested regex |
|---|---|---|---|---|---|
| `Workgroup` | text (existing `pattern="{1,15}"`) | `do_update` → `validate2_workgroup` | regex fails | `wkg_INVALID_WORKGROUP` | `^[a-zA-Z0-9][a-zA-Z0-9_\-.]+$` |
| `ServerName` | text | `do_update` → `validate2_servername` | regex fails | `wkg_INVALID_SERVERNAME` | `^[a-zA-Z][a-zA-Z0-9_-]*$` |

### Useraccounts — `Useraccounts.pm` / `partials/_usr_upd.html.ep`, `_usr_upds.html.ep`, `_usr_pwd.html.ep`, `_usr_pwds.html.ep`

| Field | Type | Controller action | Blank behavior | Error key / message | Suggested regex |
|---|---|---|---|---|---|
| `user` | text (only when `trt=ADD`) | `do_update` | `validate_acctName` fails | `usr_ACCT_NAME_HAS_INVALID_CHARS` | `/^[a-z][a-z0-9._-]+$/` |
| `FirstName` | text | `do_update` (ADD/UPD/UPS) | `return FM_NONBLANK unless $first` | `FM_NONBLANK` — "This field must not be left blank" | `/^\s*$/` |
| `LastName` | text | `do_update` (ADD/UPD/UPS) | `return FM_NONBLANK unless $last` | `FM_NONBLANK` | `/^\s*$/` |
| `Dept` | text | `do_update` (ADD/UPD) | `validate_NonEmptyString` fails | `usr_DEPARTMENT` : `STRING_VALIDATION` | `/^\s*$/` |
| `Company` | text | `do_update` (ADD/UPD) | `validate_NonEmptyString` fails | `usr_COMPANY` : `STRING_VALIDATION` | `/^\s*$/` |
| `Street` | text | `do_update` (ADD/UPD) | `validate_NonEmptyString` fails | `usr_STREET_ADDRESS` : `STRING_VALIDATION` | `/^\s*$/` |
| `City` | text | `do_update` (ADD/UPD) | `validate_NonEmptyString` fails | `usr_CITY` : `STRING_VALIDATION` | `/^\s*$/` |
| `Phone` | text | `do_update` (ADD/UPD) | `validate_Phone` fails | `usr_PHONE_NUMBER` : `PHONE_VALIDATION` | `/^\s*$/` |
| `newPass` | password | `do_update` (PWD) | `return FM_NONBLANK unless $pass1` | `FM_NONBLANK` | `/^\s*$/` |
| `newPassVerify` | password | `do_update` (PWD) | blank → mismatch | `PASSWORD_VERIFY_ERROR` | `/^\s*$/` |
| `CurPass` | password | `do_update` (PWS) | `return FM_NONBLANK unless $curpass` | `FM_NONBLANK` | `/^\s*$/` |
| `Pass` | password | `do_update` (PWS) | `return FM_NONBLANK unless $pass1 and $pass2` | `FM_NONBLANK` | `/^\s*$/` |
| `PassVerify` | password | `do_update` (PWS) | same | `FM_NONBLANK` | `/^\s*$/` |

**Skip:** `ForwardAddress` (optional), `EmailForward`/`VPNClientAccess` (selects), `groupMemberships` (checkboxes).

### Userpassword — `Userpassword.pm` / `userpassword.html.ep`

| Field | Type | Controller action | Blank behavior | Error key / message | Suggested regex |
|---|---|---|---|---|---|
| `Oldpass` | password | `change_password` (when `trt ne 'RESET'`) | `unless $oldPass` → error | `pwd_FIELDS_REQUIRED` — "All fields are required" | `/^\s*$/` |
| `Pass` | password | `change_password` (all modes) | `unless $pass && $passVerify` → error | `pwd_FIELDS_REQUIRED` | `/^\s*$/` |
| `Passverify` | password | `change_password` (all modes) | same; blank also → mismatch | `pwd_FIELDS_REQUIRED` / `pwd_PASSWORD_VERIFY_ERROR` | `/^\s*$/` |

### Portforwarding — `Portforwarding.pm` / `partials/_pf_add.html.ep`

| Field | Type | Controller action | Blank behavior | Error key / message | Suggested regex |
|---|---|---|---|---|---|
| `sport` | text | `do_display`(ADD1) → `validate_source_port` | invalid port | `pf_ERR_BADPORT` — "The ports must be a positive integer less than 65536." | `/^\s*$/` |
| `dhost` | text | `do_display`(ADD1) → `validate_destination_host` | invalid IP | `pf_ERR_BADIP` (or `pf_IN_SERVERONLY`) | `/^\s*$/` |
| `dport` | text | `validate_destination_port` | blank allowed | — | skip |
| `allow` | text | `validate_allowed_hosts` | blank allowed | — | skip |
| `cmmnt` | text | `add_portforward` | not validated | — | skip |

### Printers — `Printers.pm` / `partials/_prt_add.html.ep`, `_prt_net.html.ep`

| Field | Type | Controller action | Blank behavior | Error key / message | Suggested regex |
|---|---|---|---|---|---|
| `Name` | text | `do_update`(ADD) → `validate_printer` | regex fails | `prt_ERR_UNEXPECTED_NAME` | `/^\s*$/` |
| `Description` | text | `do_update`(ADD) → `validate_printer` | regex fails | `prt_ERR_UNEXPECTED_DESC` | `/^\s*$/` |
| `Address` | text | `do_update`(NET) → `validate_network` → `hostname_or_ip2` | invalid hostname/IP | `prt_MUST_BE_VALID_HOSTNAME_OR_IP` | `/^\s*$/` |
| `RemoteName` | text | `do_update`(NET) → `validate_network` | blank allowed (defaults to `raw`) | — | skip |
| `Location` | select | `do_update`(ADD) → `validate_printer` | fixed options | — | skip |

### Remoteaccess — `Remoteaccess.pm` / `remoteaccess.html.ep`

| Field | Type | Controller action | Blank behavior | Error key / message | Suggested regex |
|---|---|---|---|---|---|
| `SshTCPPort` | text | `do_action` | `required` fails | "field validation error" | `/^\s*$/` |
| `ValidFromNetwork` | text | `do_action` → `validate_network_and_mask` | blank OK alone; error if mask filled | `rma_ERR_INVALID_PARAMS` | `/^\s*$/` (pair with mask) |
| `ValidFromMask` | text | `do_action` → `validate_network_and_mask` | blank OK alone; error if network filled | `rma_ERR_INVALID_PARAMS` | `/^\s*$/` (pair with network) |

`rma_ERR_INVALID_PARAMS`: "Either provide both a network and subnet mask, or leave both fields blank."

### Quota — `Quota.pm` / `partials/_quo_upd.html.ep`

| Field | Type | Controller action | Blank behavior | Error key / message | Suggested regex |
|---|---|---|---|---|---|
| `Soft` | text | `do_update`(UPD) → `validate_quota` | regex fails | `quo_SOFT_VAL_MUST_BE_NUMBER` | `/^\s*$/` |
| `Hard` | text | `do_update`(UPD) → `validate_quota` | regex fails | `quo_HARD_VAL_MUST_BE_NUMBER` | `/^\s*$/` |

### Emailsettings — `Emailsettings.pm` / `partials/_mai_DEL.html.ep` (conditional on SMTP auth enabled)

| Field | Type | Controller action | Blank behavior | Error key / message | Suggested regex |
|---|---|---|---|---|---|
| `SMTPSmartHost` | text | `do_update` → `validate_DEL` → `nonblank_if_smtpauth` | error only if `SMTPAUTHPROXY_Status=enabled` | `mai_VALIDATION_SMTPAUTH_NONBLANK` | `\S+` |
| `SMTPAUTHPROXY_Userid` | text | `do_update` → `validate_DEL` | same | `mai_VALIDATION_SMTPAUTH_NONBLANK` | `\S+` |
| `SMTPAUTHPROXY_Passwd` | password | `do_update` → `validate_DEL` | same | `mai_VALIDATION_SMTPAUTH_NONBLANK` | `\S+` |

`mai_VALIDATION_SMTPAUTH_NONBLANK`: "The user id and password fields cannot be left blank if SMTP Authentication is enabled."

### Domains — `Domains.pm` / `partials/_dom_upd.html.ep`

| Field | Type | Controller action | Blank behavior | Error key / message | Suggested regex |
|---|---|---|---|---|---|
| `Domain` | text | `do_update`(ADD) → `validate_Domain` | regex fails | `dom_DOMAIN_NAME_VALIDATION_ERROR` | `/^[a-zA-Z0-9.\-]+$/` |
| `Description` | text | `do_update`(ADD/UPD) → `validate_Description` | regex fails | `dom_DOMAIN_DESCRIPTION_VALIDATION_ERROR` | `/^[\-\'\w][\-\'\w\s\.]*$/` |

**Skip:** `Forwarder`/`Forwarder2` (blank allowed — `ip_number_or_blank`), `Content`/`Nameservers` (selects).

### Groups — `Groups.pm` / `partials/_grp_add.html.ep`, `_grp_upd.html.ep`

| Field | Type | Controller action | Blank behavior | Error key / message | Suggested regex |
|---|---|---|---|---|---|
| `groupName` | text | `do_update`(ADD) → `validate_group` | regex fails | `grp_GROUP_NAMING` | `/^[a-z][\-\_\.a-z0-9]*$/` |
| `groupDesc` | text | `do_update`(ADD/UPD) → `validate_description` | regex fails | `FM_ERR_UNEXPECTED_DESC` | `/^[\-\'\w][\-\'\w\s\.]*$/` |
| `groupMembers` | checkbox group | `do_update`(ADD/UPD) → `validate_group_has_members` | none checked → count 0 | `grp_NO_MEMBERS` | JS: `checkedCount >= 1` |

### Hostentries — `Hostentries.pm` / `partials/_hos_upd.html.ep`, `_hos_ulc.html.ep`

| Field | Type | Controller action | Blank behavior | Error key / message | Suggested regex |
|---|---|---|---|---|---|
| `Name` | text | `do_update`(ADD) | regex fails | `hos_HOSTNAME_VALIDATOR_ERROR` | `/^[a-z0-9][a-z0-9-]*$/` |
| `Internalip` | text | `do_update`(ALC/ULC) → `ip_number` | fails | `FM_IP_NUMBER1` | `/^\d{1,3}(\.\d{1,3}){3}$/` |

**Skip:** `Comment`, `Macaddress`, `Externalip` (blank allowed).

### Ibays — `Ibays.pm` / `partials/_iba_upd.html.ep`, `_iba_pwd.html.ep`

| Field | Type | Controller action | Blank behavior | Error key / message | Suggested regex |
|---|---|---|---|---|---|
| `ibay` | text | `do_update`(ADD) → `validate_name` | regex fails | `iba_ACCT_NAME_HAS_INVALID_CHARS` | `/^[a-z][\_\.\-a-z0-9]*$/` |
| `newPass` / `newPassVerify` | password | `do_update`(PWD) | blank → mismatch | `iba_IBAY_PASSWD_VERIFY_ERROR` | `/^\S+$/` (both, + equality) — conditional |

**Skip:** `group`/`userAccess`/`publicAccess`/`CgiBin`/`SSL` (selects), `ibayDesc` (not validated).

### Localnetworks — `Localnetworks.pm` / `partials/_ln_add.html.ep`

| Field | Type | Controller action | Blank behavior | Error key / message | Suggested regex |
|---|---|---|---|---|---|
| `networkAddress` | text | `add_network` → `ip_number` | fails | `ln_INVALID_IP_ADDRESS` (wraps `FM_IP_NUMBER1`) | `/^\d{1,3}(\.\d{1,3}){3}$/` |
| `networkMask` | text | `add_network` → `subnet_mask` | fails | `ln_INVALID_SUBNET_MASK` | `/^(\d{1,3}(\.\d{1,3}){3}|\d{1,2})$/` |
| `networkRouter` | text | `add_network` → `ip_number` | fails | `ln_INVALID_IP_ADDRESS` (wraps `FM_IP_NUMBER1`) | `/^\d{1,3}(\.\d{1,3}){3}$/` |

### Pseudonyms — `Pseudonyms.pm` / `partials/_pse_add.html.ep`

| Field | Type | Controller action | Blank behavior | Error key / message | Suggested regex |
|---|---|---|---|---|---|
| `Pseudonym` | text | `do_update`(ADD) → `validate_new_pseudonym_name` | regex fails | `pse_VALID_PSEUDONYM_NAMES` | `/^[a-z0-9](?:[a-z0-9._!~-]{0,62}[a-z0-9-])?$/` |

---

## Modules with no eligible fields (no client-side blank-check needed)

| Module | Why |
|---|---|
| **Proxy** | only `select_field`s, no blank validation |
| **Dnf / Clamav / Yum** | selects only with fallbacks; legacy `yum*` templates are orphaned (no controller/route references them) |
| **Bugreport** | only hidden `trt` field |
| **Initial** | static content, no form |
| **Manual** | static docs, no form |
| **Reboot** | only `function` select + hidden `debug`; no error on blank |
| **Review** | displays data only, no inputs |
| **Roundcubepanel** | no form inputs; `url` is a GET param |
| **Support** | read-only licenses |
| **Swttheme** | only `Theme` select + hidden `From` |
| **Viewlogfiles** | `Filename` select defaults to `messages`; `Matchpattern`/`Highlightpattern` optional |
| **Mailanalog** | only `report_type` select used; `message_id`/`email_address` never validated |

---

## Implementation notes (for later)

1. **Standard approach:** on form submit (intercept before the server round-trip), for each
   field in the tables above run its regex; if it matches (blank/whitespace), stop submission,
   highlight the field, and show the corresponding `.lex` message. The existing jQuery submit
   interception in `public/js/sme-password.js` is the natural integration point.
2. **Reuse the server's own regexes** (the "Suggested regex" column) so client and server stay consistent.
3. **Conditional fields:** only enforce blank-checks when the enabling condition holds:
   - Emailsettings `SMTPSmartHost`/`SMTPAUTHPROXY_*` — only when SMTP authentication is enabled.
   - Remoteaccess `ValidFromNetwork`/`ValidFromMask` — only when the *other* field is non-blank.
   - Ibays `newPass`/`newPassVerify` — password-change form.
4. **Checkbox group** (`groupMembers`) is the only non-text case — use a count check, not a regex.
5. Each row carries the exact controller action and template path, so implementation can be
   traced back to source. Re-verify against source before finalizing, per `AGENTS.md`.

---

## Implementation status — Port Forwarding panel (FIRST test case)

**Status:** IMPLEMENTED and DEPLOYED to SME11 test system. Built for colleague review.

### Design decisions (agreed with stakeholders — read before resuming)

1. **No catalog changes.** `.lex` / `.po` / `.mo` files are untouched. All client-side messages
   reuse **existing** catalog keys via the template's `$c->l('KEY')` helper.
2. **No custom JS.** Validation uses native HTML5 `required` / `pattern` attributes on the
   Mojolicious form helpers. San blank case, the browser shows its own generic, browser-locale
   "Please fill out this field" message. For a format mismatch, the browser shows
   "Please match the requested format." + the fixture **localized** `title`.
3. **Minimal change** — only attributes added to helper calls; no structural/template changes.

### Files changed

- `root/usr/share/smanager/themes/default/templates/partials/_pf_add.html.ep` (source repo)
- Deployed to `/usr/share/smanager/themes/default/templates/partials/_pf_add.html.ep`
  on `sme11final1.thereadclan.me.uk` (SSH `root@sme11.thereadclan.me.uk -p 1234`).
  Remote backups of the pre-change file are kept alongside as
  `_pf_add.html.ep.bak-20261210122344` and `_pf_add.html.ep.bak-20261210122718`.

### Exact attributes added (current deployed state)

| Field | Attributes added | Localized title key | Notes |
|---|---|---|---|
| `sport` | `required => 'required'`, `pattern => '\d+(-\d+)?'` | `pf_ERR_BADPORT` | source port (single or range) |
| `dhost` | `required => 'required'`, `pattern => '(localhost\|(\d{1,3}\.){3}\d{1,3})'` | `pf_ERR_BADIP` | destination host: IP or `localhost` |
| `allow` | `pattern => '^(\d{1,3}(\.\d{1,3}){3}(/\d+)?)([\s,]+\d{1,3}(\.\d{1,3}){3}(/\d+)?)*$'` | `pf_ERR_BADAHOST` | optional; no `required`; comma/space-separated IP list or IP/mask |

Unchanged: `dport` (optional), `cmmnt` (optional), `proto` (select).

### How to resume / extend

- To test/refine this panel: SSH to SME11 (above), edit the deployed template, hard-refresh
  the browser (Ctrl/Cmd+Shift+R) to bypass the template cache.
- To move to the **next panel**, pick a module from the inventory tables above and apply the same
  pattern: add `required` + `pattern` + localized `title` (from an existing catalog key) to the
  helper calls for the fields the controller rejects when blank/malformed.
- Remember the two rules from the analysis: (a) `required` alone gates the *blank* case;
  (b) `pattern` is implicitly anchored and describes *valid* input — and the `title` only shows
  on a **pattern** mismatch, not on the `required` (blank) case.
- The remaining candidates are the other modules in the tables above (Login, Backup, Datetime,
  Directory, Workgroup, Useraccounts, Userpassword, Printers, Remoteaccess, Quota, Emailsettings,
  Domains, Groups, Hostentries, Ibays, Localnetworks, Pseudonyms). No catalog additions needed —
  every key already exists.

---

## Alternative — on-demand localization route (`GET /localize/:key`)

A proposed alternative for when the attribute-only `title` approach is insufficient (e.g. the
catalogue "required"/blank message, or per-condition messaging). **Not implemented in code — recorded
here as a design option for future work.**

### Concept

A dedicated read-only route that takes a lexical id and returns its localized string as JSON. JS
calls it (e.g. via `fetch`) and uses the result for `setCustomValidity(...)`. This keeps the wording
in the `.po`/`.mo` catalog (no new entries) and fully localizes, while avoiding pre-injecting strings
into a global JS file.

### Sketch

**Route** (in `SrvMngr.pm`, near the existing `get-locale` route):

```perl
# extra route to look up a localized string on demand (for client-side validation)
$r->get('/localize/:key')->to('initial#localize')->name('localize');
```

**Controller action** (in `Initial.pm`, beside `get_locale`):

```perl
sub localize {
    my $c = shift;
    my $key = $c->param('key');
    $c->render(json => { key => $key, text => $c->l($key) });
}
```

**JS usage:**

```js
fetch('/smanager/localize/FM_NONBLANK')
  .then(r => r.json())
  .then(d => input.setCustomValidity(d.text));
```

### Considerations

- **Authentication:** the existing `get-locale` route is top-level/public (needed on the login page).
  Decide whether `/localize` should sit inside the `$if_logged_in` block or stay public. It is
  read-only and only returns catalog strings, so the exposure is low; but if it lives behind auth,
  place the route after the `$if_logged_in` `under` block.
- **Whitelist vs arbitrary key:** passing any key is convenient but allows key enumeration/abuse.
  For an internal server tool this is usually acceptable; a whitelist is an option if stricter.
- **Caching/performance:** each call is a round-trip. For a small fixed set of strings the
  `get-locale.js.ep` injection (no extra request) is leaner; the route wins for on-demand lookup of
  many/unknown keys, or to keep JS free of hardcoded strings.
- **Response shape:** returning both `key` and `text` aids debugging and matches existing API-style
  endpoints in the app.
