# Can local bases make the four-dice state of Hontarenko and Życzkowski flat?

## Original statement

Can the real four-party state $\psi_{96}$ of Hontarenko and Życzkowski be made flat by local unitaries? More precisely, do there exist $A,B,C,D\in U(6)$ such that all $1296$ coefficients of $(A\otimes B\otimes C\otimes D)\psi_{96}$ in the standard product basis have modulus $1/36$?

## Source or original work

Mykhailo Hontarenko and Karol Życzkowski give the real state and ask whether it admits a flat representative. They cite constructions by Suhail Ahmad Rather, by Wojciech Bruzda and Karol Życzkowski, and by David Gross and Paulina Goedicke. Palash Pandya separates this state from his real classes. The preparation studies by Marcin Płodzień and colleagues and by Sambhav Gupta and colleagues leave this particular orbit undecided.

## Definitions and assumptions

The four matrices are independent complex unitaries. Set $X=12\psi_{96}=2T^{\mathrm{HZ}}$. The following data give the entries of $X$ from Table 2. Each index runs from $0$ to $5$. A row begins with the digit pair $ij$ and lists signed pairs $kl$. Each listed pair gives $X_{ijkl}$ with the indicated sign. Its magnitude is $\sqrt{2}$ in a row listing two pairs and $1$ in a row listing four. Every unlisted entry is zero. For example, $X_{0012}=\sqrt{2}$ and $X_{0025}=-\sqrt{2}$.

$00\mapsto (+12,-25)$

$01\mapsto (+20,-34)$

$02\mapsto (-11,+30,-43,+55)$

$03\mapsto (-03,-42)$

$04\mapsto (+15,-33,+40,-51)$

$05\mapsto (+01,+54)$

$10\mapsto (+31,-50)$

$11\mapsto (-04,-15,+22,-51)$

$12\mapsto (-23,-44)$

$13\mapsto (+04,-11,+22,-55)$

$14\mapsto (+03,-42)$

$15\mapsto (+10,+35)$

$20\mapsto (-41,-53)$

$21\mapsto (+04,+11,+22,+55)$

$22\mapsto (+00,-32)$

$23\mapsto (+04,-15,-22,-51)$

$24\mapsto (-20,-34)$

$25\mapsto (-13,+45)$

$30\mapsto (+05,+14)$

$31\mapsto (+00,+32)$

$32\mapsto (+15,+33,-40,-51)$

$33\mapsto (-23,+44)$

$34\mapsto (+11,+30,-43,-55)$

$35\mapsto (-21,+52)$

$40\mapsto (+02,-24,+30,+43)$

$41\mapsto (+13,+45)$

$42\mapsto (+01,-54)$

$43\mapsto (+10,-35)$

$44\mapsto (+21,+52)$

$45\mapsto (+02,+24,+33,+40)$

$50\mapsto (+02,+24,-33,-40)$

$51\mapsto (+41,-53)$

$52\mapsto (-12,-25)$

$53\mapsto (+31,+50)$

$54\mapsto (-05,+14)$

$55\mapsto (-02,+24,+30,+43)$

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Section 8. Equal amplitudes in modulus under local changes of basis

https://arxiv.org/pdf/2610.17170v1

Paper 6b31b263c7d3ca8cc5de6155 / 3 / flatness

SHA-256: 23aa97b439bf6a03a1bcd2b8ac4fab42153728c50d4d9e2a6355e08f505cbdbd

Section 8, page 21, final paragraph on that page, question on the specific local unitary class

Flat complex AME(4, 6) constructions are known [6–8]; what remains open here is whether the specific LU class of $T^{\mathrm{HZ}}$ contains one.
