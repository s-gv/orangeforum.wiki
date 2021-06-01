OrangeForum DB Schema

Users
-----

| id | domain     | email       | username | passwd_hash | about | is_superadmin | is_email_notifications_disabled | onetime_login_token | onetime_login_token_at | reset_token     | reset_at | logout_at | banned_at | archived_at | created_at | updated_at |
| -- | ---------- | ----------- | -------- | ----------- | ----- | ------------- | ------------------------------- | ------------------- | ---------------------- | --------------- | -------- | --------- | --------- | ----------- | ---------- | ---------- |
| 1  | myweb.com  | abc@xyz.com | qwerty   | some-hash   | Meeee | False         | False                           |                     | NULL                   |                 | NULL     | NULL      | NULL      | NULL        | 1-Jan-20   | 2-Feb-20   |

Groups
------

| id | name      | description      | header_msg | order     | is_restricted | is_private | is_readonly | archived_at | created_at | updated_at |
| -- | --------- | ---------------- | ---------- | --------- | ------------- | ---------- | ----------- | ----------- | ---------- | ---------- |
| 21 | off topic | misc discussions |            | 2         |  False        | False      | False       | NULL        | 10-Jan-21  | 12-Jan-21  |

- `is_restricted` means only white-listed users can post / comment.