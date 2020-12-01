Welcome to the Protection-from-rootkits wiki!

A [rootkit](https://en.wikipedia.org/wiki/Rootkit) is a collection of computer software, typically malicious, designed to enable access to a computer or an area of its software that is not otherwise allowed (for example, to an unauthorized user) and often masks its existence or the existence of other software. (Source - Wikipedia)

Rootkits are tricky these days, they are hard to identify, they often go unnoticed and they can wreck havoc to your systems' infrastructure.
An easy way is to keep check on rootkits is using `chkrootkit`. Just type `apt install chkrootkit`. After installation type the command `chkrootkit` and it'll start scanning for rootkits. You can also use `chkrootkit -q`, in order to get the results of suspicious code blocks. 