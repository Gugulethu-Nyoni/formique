# Formique-Semantq — Semantq Integration Guide

## Semantq Quick Start

Install Formique:

```bash
npm i @formique/semantq
```

Formique integrates with Semantq components and can work with smQL for API requests. Formique manages form rendering, validation, payload capture, and submission lifecycle presentation. Your application can either use Formique's built-in submission behaviour or take control of the actual submission.

### Complete Semantq Component

This example demonstrates an application-managed submission using Semantq's smQL API.

```html
@script

const formSchema = [
  [
    'text',
    'title',
    'Event Title',
    { required: true, minlength: 3 },
    { placeholder: 'Enter event title' }
  ],
  [
    'textarea',
    'description',
    'Description',
    { required: true },
    { placeholder: 'Describe the event', rows: 4 }
  ],
  [
    'date',
    'eventDate',
    'Event Date',
    { required: true }
  ],
  [
    'submit',
    'submit',
    'Create Event'
  ]
];

const formSettings = {
  formContainerId: 'event-create-formique',

  // Application performs the API request.
  applicationHandlesSubmission: true,

  // Keep the form visible and use Formique's submission lifecycle.
  submitOnPage: true,

  loadingMessage: 'Creating event...',
  successMessage: 'Event created successfully.',
  errorMessage: 'Could not create event.',

  validateBeforeSubmit: true,

  theme: 'light'
};

const formParams = {
  id: 'event-create-form',
  method: 'POST'
};

let eventFormique;

$onMount(() => {
  // 1. Render the form.
  eventFormique = new Formique(
    formSchema,
    formSettings,
    formParams
  );

  // 2. Listen for the normalised form payload.
  const formElement = document.getElementById('event-create-form');

  if (!formElement) {
    throw new Error('Event form was not rendered.');
  }

  formElement.addEventListener('form:captured', async (event) => {
    try {
      eventFormique.setSubmitting();

      const response = await api.post(
        '/event/events',
        event.detail
      );

      if (!response?._ok) {
        throw new Error(
          response?.message || 'Event creation failed.'
        );
      }

      Notification.show({
        type: 'success',
        message: response.message || 'Event created successfully.',
        duration: 3000
      });

      // Formique displays its configured success message.
      eventFormique.setSubmissionSuccess();

    } catch (error) {
      Notification.show({
        type: 'error',
        message: error.message || 'Could not create event.',
        duration: 4000
      });

      // Restore the form and allow the user to try again.
      eventFormique.setSubmissionError();
    }
  });
});

@end

@style
#event-create-formique {
  width: 100%;
}
@end

@html
<div class="event-form-panel">
  <h2>Create Event</h2>
  <div id="event-create-formique"></div>
</div>
```

**Important:** The application-managed example uses `form:captured` directly. Do not also attach a second submission controller to the same form. Formique already captures and normalises the payload.

## Understanding the Constructor

The Formique constructor signature is:

```javascript
class Formique extends FormBuilder {
  constructor(formDefinition, formSettings = {}, formParams = {}) {
    super();
  }
}
```

Always initialise Formique using this argument order:

```javascript
new Formique(formSchema, formSettings, formParams);
```

| Argument | Purpose |
|---|---|
| `formSchema` | Defines the form fields and their configuration |
| `formSettings` | Controls rendering, styling and behaviour |
| `formParams` | Defines the generated HTML form attributes |

Do not interchange `formSettings` and `formParams`.

### Constructor examples

With settings and parameters:

```javascript
new Formique(formSchema, formSettings, formParams);
```

With settings only:

```javascript
new Formique(formSchema, formSettings);
```

With schema only:

```javascript
new Formique(formSchema);
```

The settings and parameters are optional and default to empty objects.

## Form Container Configuration

Formique uses `formique` as its default mount container ID.

### Default container

```html
<div id="formique"></div>
```

No `formContainerId` setting is required when using the default container.

### Custom container

You can use any custom container ID, provided that the same ID is declared in `formSettings`.

```javascript
const formSettings = {
  formContainerId: 'custom-id'
};
```

Then use the matching container in your markup:

```html
<div id="custom-id"></div>
```

**Important:** The mount container ID is different from `formParams.id`, which identifies the generated HTML form element.

For example:

```javascript
const formSettings = {
  formContainerId: 'event-form-container'
};

const formParams = {
  id: 'event-create-form',
  method: 'POST'
};
```

```html
<div id="event-form-container"></div>
```

## Styling Configuration

Formique automatically injects its internal CSS styles by default.

You can choose between three styling approaches.

### 1. Use a built-in theme

Set `theme` in `formSettings`.

```javascript
const formSettings = {
  theme: 'light'
};
```

Available themes:

- `light`
- `dark`
- `pink`
- `indigo`
- `dark-blue`
- `light-blue`
- `dark-orange`
- `bright-yellow`
- `green`
- `purple`
- `midnight-blush`
- `deep-blue`
- `blue`
- `brown`
- `orange`

If no theme is specified, Formique uses its default theme.

### 2. Use a custom theme color

Instead of selecting a built-in theme, specify a custom color using `themeColor`.

```javascript
const formSettings = {
  themeColor: '#18A7A1'
};
```

**Important:** Use `theme` OR `themeColor`. Do not configure both together.

### 3. Disable Formique's default styling

If your application controls the entire form appearance, disable Formique's internal CSS injection.

Remove `theme` and `themeColor` from the settings and set `disableStyles: true`.

```javascript
const formSettings = {
  disableStyles: true
};
```

You can then apply your own CSS to Formique's generated markup.

```css
#formique {
  width: 100%;
}

#formique .form-input {
  width: 100%;
  border-radius: 8px;
}

#formique .form-submit-btn {
  width: 100%;
  cursor: pointer;
}
```

Your custom CSS can be provided through your application's stylesheet or injected through JavaScript where appropriate.

When `disableStyles: true` is enabled, Formique does not inject its internal styles. Your application is responsible for supplying the styling it needs.

## Submission and Lifecycle

Formique separates form rendering and payload capture from network transport.

There are two main submission approaches:

1. Formique-managed submission.
2. Application-managed submission.

The appropriate approach depends on the requirements of the application.

### A. Formique-managed submission

In this mode, Formique manages the submission request and the corresponding lifecycle UI.

```javascript
const formSettings = {
  submitOnPage: true,

  successMessage: 'Your message has been submitted.',
  errorMessage: 'Submission failed. Please try again.'
};

const formParams = {
  id: 'contact-form',
  method: 'POST',
  action: '/contact'
};

new Formique(formSchema, formSettings, formParams);
```

Formique handles the request using the configured action and method.

Use this approach for straightforward forms where Formique's built-in submission behaviour is sufficient.

### B. Application-managed submission

In application-managed mode, Formique handles form rendering, validation, payload capture, and lifecycle presentation, while the application performs the actual API request.

Enable this mode with:

```javascript
const formSettings = {
  submitOnPage: true,
  applicationHandlesSubmission: true,

  loadingMessage: 'Submitting...',
  successMessage: 'Submitted successfully.',
  errorMessage: 'Submission failed.'
};
```

The application listens for the `form:captured` event:

```javascript
const formique = new Formique(
  formSchema,
  formSettings,
  {
    id: 'contact-form',
    method: 'POST'
  }
);

const formElement = document.getElementById('contact-form');

formElement.addEventListener('form:captured', async (event) => {
  try {
    formique.setSubmitting();

    const response = await api.post(
      '/contact',
      event.detail
    );

    if (!response?._ok) {
      throw new Error(response?.message || 'Submission failed.');
    }

    formique.setSubmissionSuccess();

  } catch (error) {
    formique.setSubmissionError();
  }
});
```

In this mode, Formique does not make its own HTTP request. The application is responsible for calling its API and reporting the result through Formique's lifecycle methods.

### Application-managed lifecycle methods

Formique exposes three public methods for application-managed submissions.

#### `setSubmitting()`

Call this when the application starts its API request.

```javascript
formique.setSubmitting();
```

Formique:

- Displays the submission spinner.
- Disables the submit button.
- Removes previous inline submission errors.
- Keeps the form visible.

#### `setSubmissionError(message)`

Call this when the application request fails.

```javascript
formique.setSubmissionError();
```

You can also provide a custom error message:

```javascript
formique.setSubmissionError(
  'The event could not be created. Please try again.'
);
```

Formique:

- Hides the spinner.
- Re-enables the submit button.
- Keeps the form and entered values visible.
- Displays an inline error message.

The configured `errorMessage` is used when no custom message is supplied.

#### `setSubmissionSuccess(message)`

Call this after the application confirms that the request succeeded.

```javascript
formique.setSubmissionSuccess();
```

You can also provide a custom success message:

```javascript
formique.setSubmissionSuccess(
  'Your event has been created successfully.'
);
```

Formique replaces the form with the configured success message.

The configured `successMessage` is used when no custom message is supplied.

### Understanding submission settings

| Setting | Default | Purpose |
|---|---|---|
| `submitOnPage` | `false` | Enables Formique's built-in on-page submission behaviour |
| `applicationHandlesSubmission` | `false` | Allows the application to own the request and its outcome |
| `devMode` | `false` | Enables development diagnostics and development-only HTTPBin testing |
| `logPayload` | `false` | Explicitly enables payload logging |
| `loadingMessage` | Implementation default | Configures the submission loading message |
| `successMessage` | Implementation default | Configures the success message |
| `errorMessage` | Implementation default | Configures the error message |

**Important:** `applicationHandlesSubmission` is an explicit opt-in. It should not be enabled by default because existing Formique forms may rely on Formique's built-in submission behaviour.

When `applicationHandlesSubmission: true` is enabled, the application must handle the submission result and call the appropriate lifecycle method.

### Notifications

Application notifications and Formique's lifecycle UI are independent.

You can use both:

- Formique displays the submission state inside the form.
- `Notification.show()` displays an application-level toast.

For example:

```javascript
Notification.show({
  type: 'success',
  message: 'Event created successfully.',
  duration: 3000
});

formique.setSubmissionSuccess();
```

Notifications are optional and are not required for Formique to work.

## Repeater Fields and Automatic Payload Normalisation

Formique supports repeater fields that allow users to add multiple instances of a group of fields.

Formique automatically normalises repeater fields into structured arrays when capturing form submissions.

Developers do not need to manually convert indexed repeater fields or enable a setting for normalisation.

### Example repeater schema

```javascript
const formSchema = [
  [
    'text',
    'eventName',
    'Event Name',
    { required: true }
  ],
  [
    'repeater',
    'attendees',
    'Attendees',
    {},
    {
      minRows: 1,
      maxRows: 10,
      addButtonText: '+ Add Attendee',
      removeButtonText: 'Remove Attendee'
    },
    [
      [
        'text',
        'fullName',
        'Full Name',
        { required: true },
        { placeholder: 'Enter full name' }
      ],
      [
        'email',
        'email',
        'Email Address',
        { required: true },
        { placeholder: 'name@example.com' }
      ]
    ]
  ],
  [
    'submit',
    'submit',
    'Register Attendees'
  ]
];
```

### Normalised payload

When the form is captured, Formique produces a structured payload:

```javascript
{
  eventName: 'Annual Technology Conference',
  attendees: [
    {
      fullName: 'Jane Smith',
      email: 'jane@example.com'
    },
    {
      fullName: 'John Doe',
      email: 'john@example.com'
    }
  ]
}
```

The application receives this structured data through `form:captured`:

```javascript
formElement.addEventListener('form:captured', (event) => {
  const payload = event.detail;

  console.log(payload.attendees);
});
```

### Normalisation configuration

Formique normalises repeater arrays by default.

The advanced `compactRepeaterArrays` setting is available when an application needs to override this behaviour.

```javascript
const formSettings = {
  compactRepeaterArrays: false
};
```

| Setting | Behaviour |
|---|---|
| Omitted | Automatically normalises repeater arrays |
| `true` | Explicitly enables repeater normalisation |
| `false` | Preserves the raw repeater field representation |

For ordinary applications, omit this setting and use Formique's default normalisation.

**Important:** Repeater normalisation is a Formique responsibility. Applications should consume the resulting structured payload rather than implement their own repeater parsing.

## Development Mode and Payload Logging

Development diagnostics are separate from submission configuration.

### Development mode

```javascript
const formSettings = {
  devMode: true
};
```

`devMode` enables development diagnostics and permits the default HTTPBin testing destination.

The default HTTPBin destination is:

```text
https://httpbin.org/post
```

HTTPBin is intended for development and testing only. It is not a production submission endpoint.

Do not assume that omitting `formParams.action` creates a production API endpoint.

For production submissions, configure an appropriate action for Formique-managed submissions or use application-managed submission.

### Payload logging

To log captured payloads explicitly:

```javascript
const formSettings = {
  logPayload: true
};
```

`logPayload` is independent of `devMode`.

Use it when you want to inspect form data without enabling all development diagnostics.

For production applications, keep payload logging disabled unless it is deliberately needed.

## Complete List of Form Settings

The `formSettings` object controls Formique's rendering and behaviour.

```javascript
const formSettings = {
  // Appearance: choose one styling approach
  theme: 'light',
  // OR themeColor: '#18A7A1',
  // OR disableStyles: true,

  formContainerId: 'formique',

  requiredFieldIndicator: true,
  placeholders: true,

  // Submission
  submitOnPage: true,
  applicationHandlesSubmission: false,

  loadingMessage: 'Submitting...',
  successMessage: 'Submitted successfully.',
  errorMessage: 'An error occurred. Please try again.',

  // Validation
  validateBeforeSubmit: true,

  // Development
  devMode: false,
  logPayload: false

  // Repeater normalisation is automatic by default.
  // Advanced override:
  // compactRepeaterArrays: false
};
```

The container setting can be omitted when using the default `formique` ID.

### Important settings

| Setting | Purpose |
|---|---|
| `theme` | Selects a built-in theme |
| `themeColor` | Sets a custom theme color |
| `disableStyles` | Disables Formique's internal CSS injection |
| `formContainerId` | Specifies the mount container ID |
| `formContainerStyle` | Applies inline styles to the mount container, where supported |
| `submitOnPage` | Enables built-in on-page submission behaviour |
| `applicationHandlesSubmission` | Lets the application manage the actual submission request |
| `loadingMessage` | Configures the processing message |
| `successMessage` | Configures the success message |
| `errorMessage` | Configures the error message |
| `requiredFieldIndicator` | Displays required-field indicators |
| `placeholders` | Enables label-based placeholders |
| `validateBeforeSubmit` | Enables validation before submission |
| `compactRepeaterArrays` | Advanced override for automatic repeater normalisation |
| `devMode` | Enables development diagnostics and development-only HTTPBin testing |
| `logPayload` | Enables captured-payload logging |
| `framework` | Enables framework-specific transformations, where supported |

## Correct Constructor Usage Across All Environments

The constructor order is consistent:

```javascript
new Formique(formSchema, formSettings, formParams);
```

### With settings and parameters

```javascript
const form = new Formique(
  formSchema,
  formSettings,
  formParams
);
```

### With settings only

```javascript
const form = new Formique(
  formSchema,
  formSettings
);
```

### With schema only

```javascript
const form = new Formique(formSchema);
```

The settings and parameters are optional and default to empty objects.

---

## Integration Best Practices

For a reliable and maintainable integration:

1. Always use the constructor order `formSchema`, `formSettings`, `formParams`.
2. Keep the mount container ID separate from the generated form ID.
3. Let Formique automatically normalise repeater fields.
4. Use Formique-managed submission for straightforward forms.
5. Use `applicationHandlesSubmission: true` when the application needs to control API requests, authentication, business logic, or custom workflows.
6. In application-managed mode, listen for `form:captured` and use Formique's public lifecycle methods.
7. Do not attach multiple submission controllers to the same form.
8. Keep `devMode` and `logPayload` disabled in production unless deliberately required.
9. Do not use HTTPBin as a production endpoint.
10. Use either a built-in theme, a custom theme color, or application-controlled styling.

## Submission Responsibility Summary

| Responsibility | Formique-managed | Application-managed |
|---|---|---|
| Render form | Formique | Formique |
| Validate form | Formique | Formique |
| Normalise repeater fields | Formique | Formique |
| Capture payload | Formique | Formique |
| Perform HTTP request | Formique | Application |
| Show loading state | Formique | Formique, through lifecycle methods |
| Handle request failure | Formique | Application reports failure to Formique |
| Show success state | Formique | Formique, through lifecycle methods |
| Application notifications | Optional | Optional |

Formique provides a consistent form-building and lifecycle experience while allowing applications to choose the level of control they need over submission behaviour.
