Write to the script in this dir called "a-" (short for AWS account script).

I want it to have all the options needed to do AWS SSO login for 2 different accounts,
profiles "personal" and "ubx-sso", check current profile and caller (get-caller-identity),  
for that particular shell session.  Thus, 2 different shell sessions could be pointing  
to 2 different AWS accounts.  The user (me) would see something like:  

1) show current profile & caller
2) switch profile to personal
3) switch profile to ubx-sso
4) SSO login personal
5) SSO login ubx-sso
etc.

upon running "a-" and entering the number will run that block.  
If you think there is a better way to list the options above, please suggest  
and alternative to discuss.
If can think of other options that would be appropriate for this general  
"connect to AWS accounts script", suggest them for discussion.
My ~/.zshrc currently has a bunch rag-tag aliases to do these things,   
beginning on line 151.  They can get commented out after we have our script.

Verify that my personal profile AWS account has SSO login.
Please ask any possible design choices we might need to chat about before implementation.



