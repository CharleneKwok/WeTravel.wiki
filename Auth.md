Finished all authentication logic today wuhu!

Here to record how I fixed problems between google sign in and account(for this web app, email is unique):

1. Google sign in first and no account exists on the database:
- Just use user info provided by Google and no stored password on database.
- User can set their password on settings page after login (haven't done yet, then they can use password or Google to login
- User cannot use the same email address to sign up, which would show error. If user tries to use password to login but no password setup before, still have error.

2. Signup first and use the Google to sign in(same email address
- connect this existed account with google account, the user info still uses the original one instead Google user info. So user can use password or google to login.

PS: formik is a super nice package! I love it so much!!