https://stackoverflow.com/questions/18265940/when-is-it-ok-to-catch-nullpointerexception

<blockquote>
  <p>Effective java recommend that we shouldn't catch NullPointerException. Is it always right?</p>
</blockquote>

<p>In nearly all cases it is correct.  </p>

<p><code>NullPointerException</code> is usually a result of a bug; i.e. your application encountered a <code>null</code> object reference in a situation where it was not anticipated, and then attempted to use it.  In this scenario, since you (the programmer) did not anticipate the <code>null</code>, it is next to impossible to know whether it is safe to <em>attempt</em> to recover, and / or to know what "remediation" might be required.  So the best thing to do is to let the NPE propagate to the base level, and then treat it as a generic bug.  (In "network service" applications, it may be appropriate to return a "service error" response, and attempt to continue.)</p>

<p>The other scenario is where you (the programmer) anticipate that a <code>null</code> might be delivered.  In this case, the best strategy is (nearly always) to explicitly test for the <code>null</code> <em>before</em> you attempt to use it, thereby <em>avoiding</em> the NPE ... and the need to handle it.  There are two reasons for this:</p>

<ul>
<li><p>Exception handling is typically expensive.  Indeed it can be <em>many orders of magnitude</em> more expensive than testing for a <code>null</code>.</p></li>
<li><p>If you allow the expected NPE to happen and then catch it, you are liable to also catch other <em>unexpected</em> NPEs ... and handle them incorrectly.</p></li>
</ul>

<hr>

<p>Note that I qualified the above by saying "nearly always".  It is theoretically possible to have a scenario where explicit tests for <code>null</code> clutter up your code so much that it is at least worth <em>considering</em> allowing the NPE to happen.  However, there is still the possibility of unexpected NPEs as well ... depending on the code.  So this approach is always <em>potentially</em> fragile.  </p>

<p>(FWIW - I've never encountered a real case where this would be a good idea ...)</p>

<hr>

<blockquote>
  <p>In many cases of catching NullPointerException, catch body only calls printStackTrace().</p>
</blockquote>

<p>That is probably bad code.  Doing nothing is rarely the correct way to recover from an NPE.</p>

<blockquote>
  <p>If I don't catch NullPointerException and call printStackTrace(), how I can check the place where the exception occurred?</p>
</blockquote>

<p>You let the NPE propagate to the base level.  There you catch and print (or log) a stacktrace for <em>all</em> unhandled exceptions, and then either bail out or attempt to recover ... if that is feasible.</p>

<blockquote>
  <p>And also if I catch NullPointerException and the catch body is empty, we cannot get any stack information at that time, can we?</p>
</blockquote>

<p>Never, ever do this!  It is called "squashing" and is <em>dangerous</em>.  (Especially since, as I explained above, the NPE may be due to something that you / your code did not anticipate.)</p>

<p>And no, if you do this, you can't get the stack trace.  It is gone.</p>

<hr>

<p><strong>FOLLOWUP</strong></p>

<p>I don't place much trust / faith on some general strategies for "avoiding NPEs"<sup>1</sup>.  For instance stuff like this:</p>

<pre class="lang-java s-code-block hljs"><code><span class="hljs-keyword">return</span> (someObject != <span class="hljs-keyword">null</span>) ? someObject.toString() : <span class="hljs-string">""</span>;
</code></pre>

<p>always make me suspicious that the programmer is <em>not thinking about the problem</em>.  Why was <code>someObject</code> a <code>null</code> in the first place?</p>

<p>A NPE is caused by having a <code>null</code> in place where you don't expect it.  As such, NPEs are usually <em>symptoms</em> of a problem rather than the actual problem itself.  To my mind, NPEs are not something to be avoided.  Rather, you should be using the NPEs to find and fix the <em>root cause</em> of the unexpected <code>null</code>.  Code like the above that avoids the NPE gets in the way of that goal.</p>

<p>So I prefer / recommend strategies for avoiding <code>null</code> values in unexpected places.</p>

<ul>
<li><p>Make sure that every reference field is gets initialized to a non-null value ... unless <code>null</code> is a <em>meaningful</em> value.</p></li>
<li><p>Try to avoid having <code>null</code> as a meaningful value, especially if there is an alternative.  For instance, an empty String, a zero length array, an empty collection, a distinguished instance that means "undefined" or whatever.  Or, for Java 8 and later, use <code>Optional</code>.</p></li>
<li><p>Don't return <code>null</code> as an error or an indication of a special case.  (Throw an exception or return a distinguished value.)</p></li>
<li><p>Check early for unanticipated <code>null</code> values (e.g. <code>null</code> arguments), and throw the NPE <em>sooner rather than later</em>.</p></li>
<li><p>In the few places where a <code>null</code> argument or result is legitimate, make sure that your javadocs document this clearly and explicitly.  If there is no documentation, then the implication should be that <code>null</code> is not allowed and won't be returned.</p></li>
</ul>

<p>And wherever you get an NPE, make sure that you find and fix the <em>real</em> source of the problem ... not just the specific statement that threw the exception.</p>

<p><sup>1 - There is value in knowing about places in the standard Java APIs where <code>null</code> is used (or abused) as a return value.  For instance, <code>Class.getResourceAsStream(...)</code> or <code>HttpRequest.getParam(...)</code>.  Those "advice for avoiding NPE" documents are useful in as much that they point out these traps.</sup></p>