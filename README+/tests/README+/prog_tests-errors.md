# <picture><img alt="&nbsp;PROG TESTS &nbsp;&mdash;&thinsp;" src="https://github.com/byteshaus/read-write/blob/main/README+/_rsc/_img/logo/progtests/hor/bw-200px-rounded.png" /></picture>&thinsp;Frameworks &nbsp;&mdash;&nbsp; .&thinsp;.&thinsp;.

<h3 align="center"><blockquote>Tests must prove that <u>expected</u> exceptions get thrown, but this chapter IS NOT about this.</blockquote></h3>

<h1 align="right"> .&thinsp;.&thinsp;. &nbsp;&mdash;&nbsp; Side Errors from In and Outside</h1>

Let\s start with a life illustration and take a SPREAD Null Reference exception. Your code (you're top) doesn't throw it, but so does the third party in the test subject under some WRONG inputs. You wrap it with plausible user message...

Your test create such, the exception is thrown, everything fine. SUDDENLY the production code runs further UNINTERRUPTED with the invalid input.

Because this nasty null ref could come from:

* deeper call components,
* test framework bug,
* the test you wrote

Test frameworks, testing routines can throw errors: NOT ONLY FPOM THE CODE UNDER SCRUTINY

## OWN

## UnEXCPECTED

🔚 2025-2026..

