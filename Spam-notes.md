### Column `spam_user` on `User` model

- Updated manually

- Not counted/shown for followers/followings[^1]
- hides comments[^2]
- Not counted toward views on dashboard
- Updates spam_user of linked accounts
- Can't email regular users[^1]
- hidden from feed
- affects profile scoring (somewhat complicated to outline)

### Column `gpt_spam_flag` on `Comment` model

- Updated from gpt query
- Can be toggled in admin
- hides comment [^2]

### Column `marked_as_spam_by_user_at` on `UserAccountFlag` model

- Updated by user marking a comment as spam
- Has associated information in other columns (`marked_as_spam_by_user_body`, `marked_as_spam_by_user_id`)
- hides comment [^2]

[^1]: Spam users can interact with each other
[^2]: Single query that combines all these flags for comments
