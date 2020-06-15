Under `_data`, you will find `committee.yml`. Each person has a `name`, `role`, `email`, one available `alias_role` and `alias_email`, `img` for a headshot, and a `rollover` for a fun image that will appear when a user hovers or taps their image.

Emails are the bits before `@newtheatre.org.uk`.

Typically when updating the committee, you will need to change or remove each of the images, and update the names. No new information should be necessary.

When adding a new person to the committee, you can add the name, role, and appropriate aliases. See `_data/committee.yml` for existing examples.
```yaml
- role: External Coordinator
  name: Jim Hawkins
  email: external
  img: http://placekitten.com/400/400?image=4
  rollover: http://placekitten.com/400/400?image=7
  group: coordinator
  alias_email: edinburgh
  alias_role: Edinburgh Coordinator
```
The External Coordinator can be accessed at `external@newtheatre.org.uk` and `edinburgh@newtheatre.org.uk` depending on their purpose.