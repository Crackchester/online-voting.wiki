This Online Voting platform has been built to facilitate the needs of the Crackchester society AGM and EGM elections. It was built by Ryan Harrison for this purpose and is in no way complete. With that in mind, let's continue.

# Overview

This voting platform is an implementation of a first-past-the-post voting system. What this means is that there are multiple positions, and each candidate can run for one or more positions. The candidate with the most votes for any given position is awarded that position. There are no caveats and no limitations. One consequence of this is that, given enough votes, **a single candidate may win the election for all positions**. If you do not wish this to be the case, you may need to do some *manual engineering* of the votes (if your constitution allows for this).

## Sign-up Process

When a student signs up to get a vote, they will enter their email address. This email address will be assigned a unique code (which **should not** be shared), which will have to be submitted (automatically, the user does not have to worry about this) on every request to the website.

## Voting for Positions

Voters must select **one** candidate only for each position. After submitting their vote they are able to return and change their vote, up until such time as the committee decides to stop the election and count the votes.

## One-vote System

Each voter gets one vote. This is the way most, if not all, societies operate. To ensure this is the case, we limit the email addresses that can be used to `@student.manchester.ac.uk` and `@postgrad.manchester.ac.uk` email addresses (for which each student should only have access to one). For those who are a little more technically astute, we do not allow special characters that could duplicate votes for a given voter, such as using a `+` symbol to create a new vote.

## Anonymity

Voting in elections in most, if not all, societies is supposed to be anonymous. To achieve some degree of anonymity, we do not store any personally identifiable information in the database. Whilst this statement is technically correct, we do store a non-reversible hash of the email that a person uses to sign up. Although you can't mathematically get the email address back from the hash stored in the database, since the same email address will always produce the same hash you could theoretically figure out who voted for who by calculating the hashes for all known members of the society (known as a [dictionary attack](https://en.wikipedia.org/wiki/Dictionary_attack)). This is trivial to do, given a list of known voters and the list of hashes, so work is ongoing to secure this area of the application.

---

* [[Deployment Guide]]
  * [[Atlas MongoDB Setup]]
  * [[Amazon SES Setup]]
  * [[Amazon EC2 Setup]]
  * [[Installation Guide]]
* [[Future Development]]
  * [[Known Limitations]]
  * [[MoSCoW (Must/Should/Could/Won't have)]]
* [[Project Management]]
  * [Kanban](https://github.com/Crackchester/online-voting/projects)
  * [Issues](https://github.com/Crackchester/online-voting/issues)
  * [[Contribution Guidelines]]


