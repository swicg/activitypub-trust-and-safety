## Considerations for user registration

Servers that enable fully open registrations, meaning that anyone can make an account, make it the easiest for users to sign up. However, this comes with increased exposure to potentially bad actors. Fully open-registration servers therefore have the responsibility to invest adequately in moderation capacity. Servers with fully open registrations not doing so are some of the biggest sources of spam and deceptive accounts that potentially affect the entire network.

When it comes to onboarding users, there are trade-offs between ease of use and thus user growth on the one hand and a higher barrier to entry but fewer moderation requirements on the other. While final decisions on such trade-offs lie with individual operators, implementers can take preventative moderation steps to mitigate the risks by:

* Implementing some form of CAPTCHA in addition to requiring multiple-factor credentials, such as an existing e-mail address. Registration flows that only require a username and a password are vulnerable to automated account creation.

* Ensuring that instance software does not default to fully open registrations. Software can default to closed or invite-only registrations and make opening registrations a conscious choice by operators, rather than the other way around. 

* Ensuring that fully open registrations are a temporary setting, reverting to a moderated queue after a given period. This minimizes the risk of instances that are no longer actively maintained becoming vectors for spam. 

* Providing additional monitoring on newly created accounts. Drawing on heuristics to detect automated accounts, implementations could flag a newly created account for review. 
