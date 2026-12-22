# Query Loop and Forms

## Query Loop

Query controls vary by element, object type, integration, and Bricks version.

1. Create a minimal query in the Builder.
2. Inspect the saved query envelope and runtime query variables.
3. Search the Academy corpus for the object type and relevant hook.
4. Apply filters only to the intended element or query.
5. Test no-results, pagination/load-more, permissions, and cache behavior.

Do not assume WooCommerce or custom-field relationships are universal core object types. Feature flags and integrations can add controls and behavior.

For Bricks 2.5+ Global Filters, distinguish the shared filter definition from the filter element's own target query and presentation. Verify linked filter types and permissions; same-definition filters targeting the same query synchronize, while separate queries retain independent selections. For Geolocation filters, verify the coordinate provider, object type, index freshness, and behavior with missing coordinates or denied device-location access. Use the active schema rather than copying settings from another filter.

## Forms

Form fields and submit actions are repeaters with type-specific settings. Available actions can depend on site settings and integrations.

1. Build one field/action of each required type in the UI.
2. Inspect only its generated settings.
3. Verify server-side validation/action hooks in the active version.
4. Test success, validation failure, authorization failure, upload failure, and repeated submission.

When upgrading to Bricks 2.5+, retest custom checkbox/radio CSS and JavaScript against the fieldset/legend markup. Select fields accept one value by default; a trusted custom multi-select requires field-scoped opt-in through the documented `bricks/form/select/allow_multiple` filter (three arguments, verified in 2.5.1). Do not enable it globally or accept non-scalar input.

Treat all submitted values as untrusted. Sanitize by destination, validate permissions and nonces where applicable, restrict uploads, and keep credentials outside element data and public repositories.

Avoid disabling capability checks for create/update operations without an explicit security review. For registration forms, verify the assigned role and its effective capabilities; do not bypass privileged-role checks. Keep submitted values literal when rendering Dynamic Data: do not recursively interpret user-supplied tag syntax or weaken the active version's output escaping.
