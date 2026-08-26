# NEA Integration Flow Skill

Build a Midas REML callflow for the **NEA (Non-Emergency Automation)** demo tool.
NEA alerts share the same WebSocket connection and schema as Digital Alerts but originate from **RapidSOS Voice AI**.

---

## Sandbox vs Production differences

| Field | Sandbox | Production |
|---|---|---|
| `authorized_entity` | `noc_csp` (hardcoded) | variable `${authorized_entity}` — required input, depends on agency |
| `voice_link` URL | `https://sandbox.voice.rapidsos.com/call/${source_id}` | `https://voice.rapidsos.com/call/${source_id}` |

For **production**, add `authorized_entity` as a required field in `vars_schema` (no `required: false`) and expose it in `display_schema` so it can be configured per agency. Remove the hardcoded `noc_csp` from both `ALERT_CREATE_CIVIC` and `ALERT_CREATE_GEODETIC` and replace with `${authorized_entity}`.

---

## Architecture

### Hardcoded values (never exposed to user)

| Field | Value |
|---|---|
| `service_provider_name` | `RapidSOS Voice AI` |
| `source_can_edit` | `true` |
| `is_chat_enabled` | `false` |
| `is_media_enabled` | `false` |
| `source_id` | `nea-demo-{epoch}` (generated via EVAL) |
| `voice_link` | `https://[sandbox.]voice.rapidsos.com/call/{source_id}` |

### Required user fields (no `required: false` in vars_schema)

- `emergency_type` — enum: `BURGLARY`, `FIRE`, `MEDICAL`, `OTHER`
- `site_type` — enum: `RESIDENTIAL`, `COMMERCIAL`, `PERSONAL`
- `geodetic_location.latitude`
- `geodetic_location.longitude`
- `authorized_entity` *(production only)*

### Optional user fields

- `call_summary`, `caller_name`, `callback_number`
- `alarm_company_name`, `alarm_company_phone`
- `operator_reference`, `activation_location`
- `location` (civic: street_1, street_2, city, state, zip_code, country)
- `geodetic_location.uncertainty`, `geodetic_location.altitude`

### Internal fields (not shown in form or output card)

- `report_type`, `source_id`, `voice_link`, `timestamp`, `current_time`, `alert_create_output`

---

## State machine

```
GET_TIME → CALC_TIMESTAMP → BUILD_SOURCE_ID → BUILD_VOICE_LINK
  → SET_DEFAULT_REPORT_TYPE
  → CHECK_IS_BURGLARY → CHECK_BURGLARY_SITE → SET_RESIDENTIAL_BURGLARY / SET_COMMERCIAL_BURGLARY
  → CHECK_IS_FIRE     → CHECK_FIRE_SITE     → SET_RESIDENTIAL_FIRE / SET_COMMERCIAL_FIRE
  → CHECK_IS_MEDICAL  → SET_MEDICAL
  → ALERT_CREATE_CIVIC → (fail) → IF_GEODETIC → ALERT_CREATE_GEODETIC
  → RELEASE_SUCCESS → ALERT_UPDATE_STATUS → ALERT_ADR → END
  → RELEASE_ERROR → END
```

### report_type derivation (no CODE blocks — use IF chains)

| emergency_type | site_type | report_type |
|---|---|---|
| BURGLARY | RESIDENTIAL | Residential Burglary |
| BURGLARY | COMMERCIAL | Commercial Burglary |
| FIRE | RESIDENTIAL | Residential Fire |
| FIRE | COMMERCIAL | Commercial Fire |
| MEDICAL | any | Medical Emergency |
| OTHER / unmatched | any | Other |

Set default `report_type: Other` first, then override with IF chain.

---

## Key patterns

### Timestamp + source_id + voice_link

```yaml
- name: GET_TIME
  action: DATETIME
  store: current_time
  goto: CALC_TIMESTAMP

- name: CALC_TIMESTAMP
  action: CALC
  inputs:
    a: ${current_time.epoch}
    operator: '*'
    b: 1000
  store: timestamp
  goto: BUILD_SOURCE_ID

- name: BUILD_SOURCE_ID
  action: EVAL
  inputs:
    value: nea-demo-${current_time.epoch}
  store: source_id
  goto: BUILD_VOICE_LINK

# Sandbox:
- name: BUILD_VOICE_LINK
  action: EVAL
  inputs:
    value: https://sandbox.voice.rapidsos.com/call/${source_id}
  store: voice_link
  goto: SET_DEFAULT_REPORT_TYPE

# Production:
- name: BUILD_VOICE_LINK
  action: EVAL
  inputs:
    value: https://voice.rapidsos.com/call/${source_id}
  store: voice_link
  goto: SET_DEFAULT_REPORT_TYPE
```

### ALERT_ADR — use alert_id as URI (not source_id)

```yaml
- name: ALERT_ADR
  action: ALERT_ADR
  inputs:
    alert_id: ${alert_create_output.response_json.alert_id}
    uri: alert://${alert_create_output.response_json.alert_id}
    data_type: data.category.org.suffix
```

> Using `source_id` as URI causes `/v2/emergency-data/session` to return `{}` because the query uses the alert UUID.

### phone_t fields — do NOT initialize in `variables:`

Fields typed as `phone_t` in `vars_schema` must not appear in the `variables:` block with an empty string — Midas validates the E.164 format on save and rejects `''`.

```yaml
# vars_schema — OK
callback_number:
  __type__: phone_t
  required: false

# variables: block — do NOT include callback_number here
```

### display_schema — output card vs input form

- Fields with `format: hidden` are configurable as inputs but hidden from the output alert card.
- Set `location` and `geodetic_location` to `format: hidden` to keep the card clean.
- `voice_link` → `format: web-url`, first in `propertiesOrder`.
- `call_summary` → last in `propertiesOrder`.
- `authorized_entity` (prod) → `format: text`, first in `propertiesOrder` before `voice_link`.

---

## Reference file

`/voiceai-alert-flows/nea-demo/nea_integration_v2.yaml`
