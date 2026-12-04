+++
title = "So... What's Going On With Encryption?"
description = ""
date = 2026-12-03

[taxonomies]
tags = ["security"]
+++

If you've been paying attention to the news over the past few days, you may have noticed an unusually large number of technology companies, government agnecies, mathematicians, and computer scientists collectively losing their minds over encryption. You may have also noticed that seemingly none of them seem willing to explain what, exactly, they're losing their minds over.

On Wednesday December 2, 2026, the NSA issued [an advisory](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) urging operators of national security systems to immediately accelerate their transition to post-quantum cryptography. Later that day, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle issued a joint statement endorsing the recomendation. Matthew Prince, the CEO of Cloudflare, later confirmed that his company had been briefed on a *significant development*, and that he could not disclose the details, urging operators not to ignore or underestimate this. In a subsequent tweet, he said "but this is no longer a drill."

Meanwhile, journalists have spent the better part of a week attempting to explain computational complexity theory, cryptography, and quantum computing to the general public. We have reached the rather surreal point in history where discussions that normally take place in undergraduate computer science lectures are becoming matters of international news seemingly overnight.

So, what exactly is going on? Is encryption broken? Are your bank accounts safe? Has artificial intelligence solved one of the largest outstanding problems in mathematics? And why are we suddenly talking about quantum-resistant encryption when the apparent culprit is a collection of extraordinarily expensive computers in Virginia?

The unfortunate answer is that we do not know *exactly* what has happened. However, we know enough about the surrounding mathematics, the infrastructure that depends on it, and the statements that have been made over the past few days to understand why this is potentially a very big deal.

## The Mathematical Foundations of the Modern World
One thing you come to appreciate when studying computer science, is there is something extremely amusing about the fact that much of modern civilisation depends on our inability to solve certain mathematics problems.

When you open your banking application, send an encrypted message, connect to a remote server, install a software update, or visit a website, you are interacting with systems whose security ultimately relies on a collection of mathematical assumptions. These assumptions are not necessarily proven facts about the universe. Rather, they are problems for which humanity has not discovered efficient solutions, despite decades of concerted effort.

Consider [RSA](https://en.wikipedia.org/wiki/RSA_cryptosystem), arguably the most recognisable public-key cryptographic algorithm in existence.

Suppose I give you two prime numbers, 61 and 53, and ask you to multiply them together. You will probably have little difficulty arriving at 3,233. Now suppose I instead give you 3,233 and ask you to determine which two prime numbers were multiplied together to produce it. This is a slightly more involved problem, although still perfectly manageable.

Now imagine those prime numbers are each approximately 309 decimal digits long.

Multiplying them together remains a relatively trivial operation. Recovering those two primes from their product, however, is an entirely different proposition. This asymmetry is central to the security of RSA.

It is worth emphasising that there is nothing physically preventing a computer from factoring an RSA modulus; there are algorithms that can do precisely that. The problem is that the computational resources required by the best publicly known classical algorithms make factoring properly generated RSA-2048 keys impractical.

Elliptic curve cryptography, which underpins an enormous proportion of modern internet infrastructure, relies on a different mathematical problem known as the elliptic curve discrete logarithm problem. The underlying principle is similar: performing an operation in one direction is computationally inexpensive, while reversing that operation is believed to be extraordinarily difficult.

The important word here is *believed*.  We have never actually *proven* that these problems can't be solved efficiently. What we do have is a substantial body of evidence that they probably cannot be, and have constructed cryptographic systems around that assumption.

There is, of course, nothing inherently unreasonable about this. Cryptographers are very aware of these limitations. The mathematical foundations of these systems have been subjected to extraordinary scrutiny by some of the most capable mathematicians in the world. Nevertheless, there remains a fundamental distinction between demonstrating that no efficient algorithm is currently known and demonstrating that no efficient algorithm can possibly exist.

The entire situation we find ourselves in this week revolves around that distinction.

## A Problem Approaximately Fifty Years in the Making
In 1971, Stephen Cook published a paper that helped formalise what would become one of the most consequential unanswered questions in computer science: does P equal NP?

For those of you fortunate enough not to have spent part of your university education studying computational complexity theory, P is the class of decision problems that can be solved in polynomial time. NP is the class of decision problems for which a proposed solution can be verified in polynomial time. The question of whether P equals NP is, loosely speaking, a question about whether problems whose solutions can be efficiently verified can also be efficiently solved. This problem has evaded an answer for decades, eventually earning its spot as one of the seven Millenium Prize problems.

Returning to our example involving prime numbers for a moment, verifying that somebody has correctly factored a large integer is trivial compared with discovering those factors in the first place. I can simply multiply the supplied factors together and check that the result matches the original number. Integer factorisation, expressed appropriately as a decision problem, belongs to NP, it is not however, known to be NP-complete. These are important distinctions because breaking RSA does not require solving the P versus NP problem. If somebody were to discover a polynomial-time classical algorithm for integer factorisation tomorrow, this would be an extraordinary mathematical breakthrough with enormous implications for cryptography. It would not, however, establish that P equals NP. It is entirely possible that integer factorisation belongs to P while P and NP remain distinct.

Conversely, a constructive proof that P equals NP could have implications extending well beyond integer factorisation and elliptic curves. Depending on the efficiency and practicality of the resulting algorithms, it could undermine the computational assumptions behind virtually all conventional computational cryptography.

There is also an important distinction between polynomial time and practical execution time. An algorithm with a running time of O(n^100) is *technically* polynomial. It is also spectacularly useless for most practical purposes. Merely proving that an efficient algorithm exists in the complexity-theoretic sense does not necessarily mean that somebody can decrypt your emails tomorrow morning.

Nevertheless, if we were to discover genuinely practical algorithms for solving problems previously considered computationally intractable, the consequences would be difficult to overstate.

Which brings us to quantum computers.

## We Already Expected This to Happen
One of the more fortunate aspects of this entire situation is that the cryptographic community has spent the better part of three decades preparing for something broadly resembling it.

In 1994, mathematician Peter Shor demonstrated that a sufficiently capable quantum computer could solve integer factorisation and discrete logarithm problems in polynomial time. This presented a fairly signfiicant problem for RSA and elliptic curve cryptography.

The saving grace was that nobody possessed a quantum computer remotely capable of executing Shor's algorithm against the cryptographic parameters used in practice. Consequently, we have spent decades occupying a somewhat peculiar position: we know that an algorithm exists which could render most of our public-key cryptography obsolete, but we have not historically possessed the machinery required to execute it at the necessary scale. Rather than waiting for that machinery to materialise, cryptographers began investigating alternative mathematical problems that appeared resistant to both classical and quantum algorithms. This field became known as "post-quantum cryptography".

In 2016, the United States National Institute of Standards and Technology began a formal process to evaluate and standardise post-quantum cryptographic algorithms. In August 2024, it published its first three standards: ML-KEM, ML-DSA, and SLH-DSA. ML-KEM provides a mechanism through which two parties can establish a shared secret over an insecure channel. ML-DSA and SLH-DSA provide mechanisms for generating and verifying digital signatures. The former two are based on structured lattice problems, while the latter relies on cryptographic hash functions.

These algorithms do not, by themselves, require quantum computers. You can run them on the computer or phone you are using to read this article. [Every iMessage for example, is encrypted using post-quantum cryptography.](https://support.apple.com/en-ca/guide/security/secc7c82e533/web) Their name refers to the type of adversary they are designed to withstand, rather than the type of hardware necessary to use them.

The intention was to gradually migrate the world's digital infrastructure away from cryptographic algorithms vulnerable to quantum computers before those computers became sufficiently capable to present a practical threat. We had been operating on the assumption that we had some amount of time to accomplish this. The events of this week suggest that we may need to revisit that assumption.

## Enter Anthropic
Over the final weekend of November, rumours began circulating that Anthropic had achieved a substantial breakthrough in cryptanalysis using an unreleased frontier AI model. Depending on which corner of the internet you inhabited, Anthropic had either broken RSA-2048, rendered elliptic curve cryptography obsolete, compromised post-quantum encryption, or effectively solved P versus NP.

What actually emerged on November 30 was a collection of [four mathematical papers](https://github.com/anthropics/formal-math/tree/main/lattices) concerning lattice cryptography, including a theoretical quantum algorithm that, under certain conditions, asymptotically outperforms previously known approaches to solving problems underlying ML-KEM and ML-DSA. This was an impressive result, but it was not the cryptographic apocalypse that had been promised by several days of increasingly deranged speculation on social media.

The attack is extraordinarily computationally expensive when applied to the parameters actually used by the standardised algorithms. In fact, it is substantially less practical than existing attacks. The circumstances under which its superior asymptotic behaviour becomes relevant are so far removed from real-world cryptographic deployments that it does not currently present a practical threat. The newly formed [Cryptography Incident Review Group](https://cirg.org/statements/1/), whose members had reviewed the research before publication, confirmed as much. The United Kingdom's National Cyber Security Centre likewise concluded that the research did not compromise the security of deployed ML-KEM and ML-DSA implementations.

At this point, I was prepared to write the entire saga off as another interesting development in AI-assisted mathematical research that had been wildly misrepresented by the press and people on Twitter.

Then Wednesday happened.

## Wednesday December 2: All Hell Breaks Loose
On December 2, the NSA published a statement advising the immediate acceleration of the transition to post-quantum cryptography.

The agency explicitly attributed its concern, in part, to recent discoveries privately disclosed by frontier AI companies affecting cryptographic systems already in use. This was not simply another reminder that quantum computers would eventually become a problem. The NSA was identifying advances in artificial intelligence as an additional threat to existing cryptography.

A subsequent joint statement from the NSA, the Cybersecurity and Infrastructure Security Agency, and the Office of the National Cyber Director sought to reassure the public that recent AI advances did not constitute an immediate and widespread threat to existing cryptography.

Then came the [joint statement from eight technology companies.](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)

> *A joint statement from Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, and Oracle:*

> We strongly support the guidance issued by the U.S. government urging organizations to move to the algorithms in the National Institute of Standards and Technology (NIST) Post-Quantum Cryptography (PQC) standards and to accelerate the migration as soon as possible. We are working to support organizations and governments in implementing this change across the internet.

[Then CloudFlare's CEO takes to Twitter:](https://x.com/eastdakota/status/2128329678633287903?s=20)
> Do not ignore this. Do not underestimate it. Yes, we were briefed on something. Yes, it’s a big deal. No, we can’t give you all the details yet. But it is urgent to move encrypted systems to post-quantum (maybe more appropriately called post-AI) standards.

I want to spend a moment discussing why I find this particular development concerning, because I have seen a considerable number of people dismiss the entire situation as AI industry hype. If this were simply Anthropic issuing a press release about how extraordinarily capable its newest model was, I would be considerably more skeptical. AI companies have an obvious commercial incentive to exaggerate the capabilities of their products. The industry is hardly known for its restraint in this regard.

However, OpenAI and Anthropic are direct competitors. Amazon, Microsoft, and Google are direct competitors across several industries. Apple has an enormous interest in maintaining consumer confidence in the security of its devices. Cloudflare operates a substantial portion of the infrastructure through which the world's internet traffic passes, and its business depends heavily on the security of that infrastructure. These companies do not all have identical commercial incentives. In particular, encouraging their customers to believe that the cryptographic foundations of their products may be compromised is not obviously in their collective commercial interest. Migrating those products will also be expensive and operationally difficult.

Then there is the NSA. There are many things one could reasonably say about the National Security Agency, but I do not generally consider it an organisation prone to publicly panicking about cryptography. Cryptography is, quite literally, one of the primary reasons the agency exists.

None of this constitutes mathematical evidence that a particular algorithm has been broken. Government agencies and technology companies are capable of overreacting, miscommunicating, and acting on incomplete information. Nevertheless, the breadth of this response suggests that something worth taking seriously has been disclosed.

Perhaps most concerningly, Cloudflare's Matthew Prince subsequently clarified that the development prompting his urgent warning was separate from the publicly disclosed lattice cryptography research.

[The Guardian](https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption) has also reported that the UK's National Cyber Security Centre confirmed the discovery behind the advisory concerned other cryptographic algorithms.

In other words, we cannot simply point to Anthropic's four papers, observe that the attack is impractical, and conclude that the matter is settled. There is another shoe, and as of the time of writing, it has not publicly dropped.

## What's Actually Been Broken?
**We do not know.**

I cannot emphasise that enough. I have seen people confidently declare that RSA is broken, elliptic curve cryptography is broken, or that the United States government is concealing a proof that P equals NP. None of those conclusions has been publicly established.

There are, however, some interesting clues.

Cryptography engineer Filippo Valsorda published an [excellent analysis of the NSA advisory on December 2.](https://words.filippo.io/nsa-advisory/) Reading the recommendations in the context of previous NSA guidance, Valsorda suggests that the advisory is consistent with a substantial reduction in the security of commonly used 256-bit elliptic curves, including P-256 and Curve25519.

> The summary is:
> - 256-bit elliptic curves (P-256 and Curve25519/X25519/Ed25519) are likely broken or significantly weaker than we thought;
> - RSA and P-384 might be fine as an interim solution, but attacks only get better and quantum computers are still coming, so they can only be a stopgap;
> - ML-DSA and ML-KEM are doing fine and it’s what we need to move to ASAP, much quicker than we had planned.

He also notes that RSA and larger elliptic curves may remain viable as temporary alternatives, while the agency's recommendations regarding ML-KEM and ML-DSA suggest that the standardised post-quantum algorithms remain suitable for deployment.

This is an informed interpretation of the advisory, not a confirmation of what was disclosed. Nevertheless, it illustrates why the details of these announcements matter considerably more than their headlines. An attack that reduces the effective security of a cryptographic algorithm from 128 bits to 100 bits is an important result, but its implications differ dramatically from an attack that reduces it to 50 bits. An attack requiring a billion dollars of specialised computing infrastructure presents a fundamentally different threat from an attack that can be executed on a consumer laptop. Both might warrant the urgent migration of national security systems, but only one would immediately place essentially everybody at risk.

There is also a rather significant qualification in the government's reassurance that recent advances do not present an immediate *and* widespread threat. An attack can be immediate without being widespread. It can be widespread in its theoretical applicability without being immediately practical. It can be prohibitively expensive for ordinary criminals while remaining entirely accessible to a nation-state. Without knowing the nature of the discovery or its computational requirements, we cannot distinguish between these scenarios.

My own entirely unfounded speculation earlier this week was that somebody might have discovered a non-constructive proof that integer factorisation is in P. Such a result would be particularly fascinating because it could establish the existence of a polynomial-time algorithm without necessarily furnishing a practical means of executing one.

I have absolutely no evidence that this is what has happened, this is effectively a guess, and I would encourage you not to mistake my personal mathematical speculation for reporting. At present, the public information does not justify that conclusion.

## Harvest Now, Decrypt Later
Here is where things become considerably less pleasant.

Suppose you sent somebody an encrypted message in 2018. Suppose the message was intercepted by an intelligence agency, but the agency was unable to decrypt it. What do you suppose the agency did with that encrypted message?

There is a reasonable possibility that it stored it.

Intelligence agencies and other well-resourced adversaries have understood the long-term implications of quantum computing for decades. They are consequently incentivised to intercept and retain encrypted communications today in the hope that advances in mathematics, computing, or cryptanalysis will allow them to decrypt those communications in the future. This practice is known as *harvest now, decrypt later*, and the NSA explicitly identified it in Wednesday's advisory.

There is no requirement for an adversary to know how to decrypt a piece of information when they collect it. Storage is relatively inexpensive, particularly in comparison with the potential intelligence value of the information being collected. An adversary can simply retain the encrypted traffic until the underlying cryptographic assumptions cease to be valid.

The uncomfortable implication is that migrating to stronger cryptography tomorrow does not retroactively protect communications that were intercepted yesterday. It does not matter whether you generate a new key, update your messaging application, or replace your entire digital infrastructure. If somebody already possesses the information necessary to exploit a future weakness in the algorithm protecting an earlier communication, there may be nothing you can do to recover its confidentiality.

Forward secrecy, a feature of modern secure communication protocols, helps protect historical communications against the subsequent compromise of long-term private keys. It does not necessarily protect those communications against a fundamental mathematical breakthrough targeting the ephemeral key exchange algorithm itself.

Consider the implications of this for diplomatic communications, confidential medical records, corporate trade secrets, intelligence operations, government correspondence, and the communications of journalists and political dissidents. Some of this information will remain sensitive for decades. Some of it will remain sensitive for the remainder of a person's life. There may already exist enormous archives of encrypted information whose owners are waiting for precisely the sort of mathematical developments we are currently discussing. That, to me, is one of the most disturbing aspects of this entire situation.

## Encryption is Only Half the Problem
Another unfortunate consequence of the way this story has been reported is that the word *encryption* has been used to encompass essentially all of cryptography. Encryption provides confidentiality. It ensures that information cannot be read by an unauthorised party. However, cryptography also provides mechanisms for establishing authenticity and integrity.

Digital signatures are particularly important here. When I distribute a piece of software and sign it with my [GPG key](./openpgp/), I am providing a mechanism through which somebody else can establish that the software was signed using my private key and has not subsequently been modified. The same underlying principle is used to authenticate operating system updates, firmware, financial transactions, security certificates, and countless other components of modern computing.

If an adversary can derive a signing key from its corresponding public key, they can potentially produce signatures that are mathematically indistinguishable from signatures produced by the legitimate owner. Imagine an adversary being able to forge the signature of an operating system vendor. Or the signature used to authenticate firmware for an industrial control system. Or a certificate authority whose trust relationships underpin HTTPS.

The consequences are obviously contingent upon the particular algorithm compromised and the additional security mechanisms employed by the affected systems. A compromised signature algorithm would not automatically grant somebody unrestricted access to every computer using it. It would, however, invalidate a fundamental security assumption upon which those systems rely.

This is particularly problematic in the context of embedded hardware. Replacing the cryptography used by a web server can be relatively straightforward. Replacing cryptographic algorithms embedded into the immutable boot ROM of a device expected to remain operational for twenty years is considerably less straightforward. The NSA specifically highlighted firmware signatures and hardware roots of trust in its advisory for precisely this reason.

We are not merely discussing whether somebody can read your private messages. We are discussing how computers determine which information, software, and identities they are supposed to trust.

## Are AES-256 and SHA-256 Also Broken?
There is an important distinction between public-key cryptography and symmetric cryptography that has been largely absent from mainstream reporting. RSA and elliptic curve cryptography are primarily used for purposes such as authentication, digital signatures, and establishing shared secrets. The actual bulk encryption of your data is generally performed using symmetric algorithms such as AES or ChaCha20. These algorithms do not rely on integer factorisation or discrete logarithms.

Likewise, cryptographic hash functions such as SHA-256 rely on different security properties entirely. A breakthrough in integer factorisation would not, by itself, imply a practical means of reversing SHA-256 or finding collisions. 

Even in the context of quantum computing, these distinctions are important. Shor's algorithm presents a fundamental threat to RSA and elliptic curve cryptography. Grover's algorithm provides a quadratic speedup for generic search problems, which has implications for symmetric cryptography, but does not produce an equivalent catastrophic reduction in its security. This is one of the reasons AES-256 remains an important component of post-quantum security recommendations.

However, the security of a cryptographic system is only as strong as the relevant components upon which it depends. AES-256 is of limited consolation if an adversary can reconstruct the shared secret from which its encryption key was derived. A system can employ an extraordinarily strong symmetric cipher and still be vulnerable because its public-key cryptography has failed.

As of December 3, there has been no public confirmation that full-round AES or SHA-256 has been practically broken by an AI-assisted mathematical discovery.

## Why AI Changes the Equation
The interesting thing about artificial intelligence in this context is that it does not necessarily need to perform the cryptographic attack itself. There seems to be a popular conception of AI breaking encryption wherein a large language model is fed an encrypted message, spends an extraordinary amount of time thinking about it, and subsequently produces the original message.

This is not primarily what concerns me. What concerns me is the possibility of artificial intelligence discovering an entirely new mathematical algorithm that allows ordinary computers to perform operations that were previously computationally infeasible.

If an AI model requires a million dollars of computing resources to decrypt a single message, its utility as a cryptanalytic tool is relatively limited. If an AI model requires a million dollars of computing resources to discover an algorithm that subsequently allows ordinary computers to efficiently decrypt millions of messages, we have an entirely different problem.

Mathematics is also a particularly interesting domain for artificial intelligence because mathematical reasoning can, in many circumstances, be formally verified. Systems such as Lean allow mathematical proofs to be represented in a machine-checkable form. An AI model can propose a proof, and a comparatively small trusted verification system can establish whether that proof is valid relative to its formal definitions and axioms.

This does not solve every problem involved in AI-assisted mathematics. Formalising the correct statement is itself an important task, and establishing the practical usefulness of a result requires additional analysis. Nevertheless, it provides a mechanism for distinguishing a genuinely novel mathematical discovery from a language model confidently producing nonsense.

We do not need to develop artificial general intelligence, artificial superintelligence, or whatever other term Silicon Valley is currently using to describe its aspirations for divinity in order for this to become a problem. We simply need to develop a system capable of making meaningful advances in a sufficiently narrow branch of mathematics; which... [we have](https://en.wikipedia.org/wiki/Alp%C3%B6ge's_proof_of_the_Riemann_hypothesis).

There is a rather unfortunate asymmetry here. Cryptographers must defend their assumptions against every feasible mathematical technique an adversary might discover. An adversary needs to discover only one sufficiently effective technique.

## Fortunately, We Aren't Starting From Scratch
Had something resembling this happened in 2006 rather than 2026, we would be in a considerably worse position.

We have standardised post-quantum cryptographic algorithms. We have implementations of those algorithms in major cryptographic libraries. We have experience integrating them into network protocols, and considerable portions of internet infrastructure have already begun deploying post-quantum key establishment. Cloudflare, Google, and other major infrastructure providers have spent years preparing for a transition of precisely this nature.

One particularly useful approach is known as hybrid cryptography, wherein a properly designed protocol combines a conventional cryptographic algorithm with a post-quantum algorithm. The intention is that the resulting shared secret remains secure provided at least one of the underlying mechanisms remains secure. This provides some protection against the possibility that our confidence in either the established or the newer mathematical assumptions is misplaced.

There is also considerable value in diversifying the mathematical foundations of cryptographic systems. ML-KEM and ML-DSA both rely on structured lattice problems, whereas SLH-DSA relies on hash functions. A discovery fundamentally undermining structured lattice cryptography would not necessarily have equivalent implications for a hash-based signature scheme.

Post-quantum cryptography is not mathematically invulnerable. It is simply the best collection of alternatives we have developed through years of research, standardisation, and scrutiny. Ironically, the threat of quantum computers may have inadvertently prepared us for a threat originating from entirely classical computers. We should be exceptionally grateful that the work necessary to develop these alternatives was undertaken long before this week.

## The Engineering Problem
As a software engineer, the prospect of migrating the world's cryptographic infrastructure is arguably more immediately concerning to me than the mathematical developments themselves.

Finding a better cryptographic algorithm is one problem. Deploying that algorithm across billions of devices, thousands of organisations, and decades of accumulated software is another problem entirely. There are banks running infrastructure older than I am. There are industrial systems that cannot be taken offline without substantial economic consequences. There are devices whose manufacturers have ceased to exist. There are organisations that do not possess a complete inventory of the cryptographic algorithms employed throughout their infrastructure. There are also software dependencies whose maintainers may not appreciate that they are responsible for cryptographic decisions affecting millions of downstream users.

Cryptographic migrations require coordination between libraries, applications, operating systems, hardware vendors, standards organisations, certificate authorities, network operators, and the people responsible for keeping production systems operational throughout the process.

Post-quantum algorithms also have different performance characteristics, key sizes, signature sizes, and bandwidth requirements. A protocol designed around relatively compact elliptic curve signatures may not be able to accommodate a considerably larger replacement without additional engineering work. Simply issuing a new standard does not cause the world's existing infrastructure to spontaneously adopt it.

One concept that will become increasingly important in the coming years is *cryptographic agility*: the ability of a system to replace its cryptographic algorithms without fundamentally redesigning the system itself.

For a considerable period of time, software engineers have been able to select an established cryptographic algorithm with the reasonable expectation that it would remain suitable for a substantial portion of the operational lifetime of their software. We may be entering a period in which that expectation is no longer particularly safe.

Cryptographic algorithms need to become replaceable infrastructure rather than permanent architectural assumptions. That means designing systems capable of negotiating new algorithms, rotating keys, migrating signatures, and retiring obsolete cryptographic mechanisms without requiring a wholesale replacement of the systems employing them. It also means ensuring that this flexibility cannot itself be exploited through downgrade attacks or insecure algorithm negotiation.

None of this is particularly glamorous engineering work. All of it is extraordinarily important.

## What Should You Actually Do?
If you are an ordinary person reading this article, the situation is probably considerably less actionable than some of the headlines might suggest. You do not need to withdraw all of your money from your bank, stop using the internet, or begin communicating exclusively through handwritten letters. There is no publicly established evidence that the confidentiality of your everyday communications has universally ceased to exist.

You should keep your operating system, web browser, messaging applications, and other software up to date. You should favour services that have demonstrated a commitment to modern cryptographic standards. You should also continue employing the ordinary security practices that protect you against threats considerably more commonplace than novel cryptanalytic algorithms. Changing all of your passwords will not remedy a mathematical weakness in public-key cryptography. Neither will purchasing a VPN.

If you are responsible for software or infrastructure, however, I would take this opportunity to investigate what cryptographic algorithms your systems actually use. Pay particular attention to TLS termination, internal service-to-service communication, SSH, certificate management, code signing, firmware validation, and the confidentiality requirements of the information you process. Determine whether your vendors and cryptographic libraries support standardised post-quantum algorithms, whether hybrid key establishment is available, and what will be required to transition your systems without introducing compatibility or security regressions. Prioritise systems processing information that must remain confidential for extended periods, as well as signing mechanisms that will be difficult to replace in the future.

And please, for the love of God, do not attempt to invent your own cryptographic algorithm because you read an alarming news article.

There are people considerably more qualified than either of us who have dedicated their entire professional lives to this problem.

As for myself, I will be reviewing the cryptographic tools I use, including my GPG and SSH keys. That does not mean that generating another conventional elliptic curve key magically resolves the underlying concern. It means understanding which algorithms my tools support, what their limitations are, and how I can transition as suitable alternatives become available.

## A New Era of Uncertainty
The thing that has stuck with me over the past few days is not necessarily the possibility that somebody has broken RSA or substantially weakened elliptic curve cryptography. It is the possibility that the rate at which we discover weaknesses in cryptographic systems is about to change.

Much of our confidence in established cryptographic algorithms comes from the fact that extraordinarily capable human beings have spent decades attempting to break them without succeeding. That remains meaningful evidence. However, it is evidence accumulated under a particular set of historical circumstances.

If artificial intelligence allows us to investigate mathematical approaches at a scale or rate previously inaccessible to human researchers, we may need to reassess how much confidence we derive from the historical absence of breakthroughs. An algorithm surviving thirty years of human cryptanalysis tells us something important about its security. It does not necessarily tell us that it will survive thirty years of AI-assisted cryptanalysis.

This applies equally to post-quantum cryptography. The algorithms we are migrating towards are themselves predicated upon mathematical assumptions. They have been carefully selected and extensively studied, but their security is not independent of our future ability to solve mathematical problems.

I do not believe this means cryptography is doomed. Information-theoretically secure constructions exist, albeit with significant practical limitations, and advances in mathematics can enable the development of stronger cryptographic systems just as readily as they can undermine existing ones.

What I do believe is that we may be entering an era in which cryptographic infrastructure must evolve considerably more rapidly than it has historically. We have spent decades preparing for the possibility that computers might eventually become powerful enough to defeat our cryptography. We are now confronting the possibility that computers might become capable of discovering mathematics that allows them to defeat our cryptography without becoming substantially more powerful at all.

Those are two fundamentally different problems, and unlike the first, we have very little idea how to put a timeline on the second.

## So, Is Encryption Broken?
As of the time of writing, we have no publicly available evidence that modern cryptography has universally failed.

We do have confirmation that frontier AI companies have privately disclosed cryptanalytic discoveries to the United States and British governments, that those discoveries affect cryptographic systems currently in use, and that several of the world's largest technology companies consider the situation serious enough to jointly endorse an accelerated migration to post-quantum cryptography.

We have also been told that the publicly disclosed research concerning lattice cryptography is not the discovery responsible for the latest warnings.

What that discovery actually is remains unknown to the public.

I would love to see the mathematics. I would like to know which computational problem has been attacked, what the resulting algorithm's complexity is, how it performs against real-world parameters, whether the result is constructive, whether it generalises, and what computational resources are required to exploit it. Until that information becomes available, anything more specific is speculation.

I am not suggesting that everybody should panic. I am suggesting that we should pay *very* close attention to what happens next.

The fact that the NSA, OpenAI, Anthropic, Apple, Amazon, Google, Microsoft, Oracle, and Cloudflare are collectively telling us to accelerate a migration that was already underway is enough for me to take the situation seriously.

For the better part of half a century, we have built an increasingly interconnected civilisation upon the assumption that certain mathematics problems are very, very difficult to solve.

It would appear that somebody has recently given us a reason to reconsider at least one of those assumptions.

I sincerely hope we find out which one soon.