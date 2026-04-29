Pseudo random number generators supported in Warteschlangensimulator:

| Name | Implementation details | Info | Notes |
| --- | --- | --- | --- |
| ThreadLocalRandom | <a href="https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/concurrent/ThreadLocalRandom.html">JavaDoc</a> | <a href="https://en.wikipedia.org/wiki/Linear_congruential_generator">Wikipedia</a> |  LCG + Mix function, default PRNG in Warteschlangensimulator |
| Random | <a href="https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/Random.html">JavaDoc</a> | <a href="https://en.wikipedia.org/wiki/Linear_congruential_generator">Wikipedia</a> | |
| SecureRandom | <a href="https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/security/SecureRandom.html">JavaDoc</a> | | cryptographically secure, slow |
| Well512a | <a href="https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/random/Well512a.html">JavaDoc</a> | <a href="https://en.wikipedia.org/wiki/Well_equidistributed_long-period_linear">Wikipedia</a> | |
| Well1024a | <a href="https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/random/Well1024a.html">JavaDoc</a> | <a href="https://en.wikipedia.org/wiki/Well_equidistributed_long-period_linear">Wikipedia</a> | |
| Well19937a | <a href="https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/random/Well19937a.html">JavaDoc</a> | <a href="https://en.wikipedia.org/wiki/Well_equidistributed_long-period_linear">Wikipedia</a> | |
| Well19937c | <a href="https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/random/Well19937c.html">JavaDoc</a> | <a href="https://en.wikipedia.org/wiki/Well_equidistributed_long-period_linear">Wikipedia</a> | |
| Well44497a | <a href="https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/random/Well44497a.html">JavaDoc</a> | <a href="https://en.wikipedia.org/wiki/Well_equidistributed_long-period_linear">Wikipedia</a> | |
| Well44497b | <a href="https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/random/Well44497b.html">JavaDoc</a> | <a href="https://en.wikipedia.org/wiki/Well_equidistributed_long-period_linear">Wikipedia</a> | |
| MersenneTwister | <a href="https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/random/MersenneTwister.html">JavaDoc</a> | <a href="https://en.wikipedia.org/wiki/Mersenne_Twister">Wikipedia</a> | |
| ISAAC | <a href="https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/random/ISAACRandom.html">JavaDoc</a> | <a href="https://en.wikipedia.org/wiki/ISAAC_(cipher)">Wikipedia</a> | cryptographically secure |
| XoRoShiRo128++ | <a href="https://github.com/A-Herzog/Warteschlangensimulator/blob/master/SimSystem/src/main/java/mathtools/distribution/tools/XoRoShiRo128PlusPlus.java">Implementation</a> | <a href="https://en.wikipedia.org/wiki/Xorshift">Wikipedia</a> | |
| XoRoShiRo128** | <a href="https://github.com/A-Herzog/Warteschlangensimulator/blob/master/SimSystem/src/main/java/mathtools/distribution/tools/XoRoShiRo128StarStar.java">Implementation</a> | <a href="https://en.wikipedia.org/wiki/Xorshift">Wikipedia</a> | |
| XoRoShiRo64** | <a href="https://github.com/A-Herzog/Warteschlangensimulator/blob/master/SimSystem/src/main/java/mathtools/distribution/tools/XoRoShiRo64StarStar.java">Implementation</a> | <a href="https://en.wikipedia.org/wiki/Xorshift">Wikipedia</a> | |
| XoRoShiRo256++ | <a href="https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/random/package-summary.html">JavaDoc</a> | <a href="https://en.wikipedia.org/wiki/Xorshift">Wikipedia</a> | Requires Java 17 or later (*) |
| L32X64Mix | <a href="https://github.com/A-Herzog/Warteschlangensimulator/blob/master/SimSystem/src/main/java/mathtools/distribution/tools/L32X64Mix.java">Implementation</a> | <a href="https://dl.acm.org/doi/10.1145/3485525">LXM paper</a> | |
| L64X128Mix | <a href="https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/random/package-summary.html">JavaDoc</a> | <a href="https://dl.acm.org/doi/10.1145/3485525">LXM paper</a> | Requires Java 17 or later (*) |
| L64X128** | <a href="https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/random/package-summary.html">JavaDoc</a> | <a href="https://dl.acm.org/doi/10.1145/3485525">LXM paper</a> | Requires Java 17 or later (*) |
| L64X256Mix | <a href="https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/random/package-summary.html">JavaDoc</a> | <a href="https://dl.acm.org/doi/10.1145/3485525">LXM paper</a> | Requires Java 17 or later (*) |
| L64X1024Mix | <a href="https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/random/package-summary.html">JavaDoc</a> | <a href="https://dl.acm.org/doi/10.1145/3485525">LXM paper</a> | Requires Java 17 or later (*) |
| L128X128Mix | <a href="https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/random/package-summary.html">JavaDoc</a> | <a href="https://dl.acm.org/doi/10.1145/3485525">LXM paper</a> | Requires Java 17 or later (*) |
| L128X256Mix | <a href="https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/random/package-summary.html">JavaDoc</a> | <a href="https://dl.acm.org/doi/10.1145/3485525">LXM paper</a> | Requires Java 17 or later (*) |
| L128X1024Mix | <a href="https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/random/package-summary.html">JavaDoc</a> | <a href="https://dl.acm.org/doi/10.1145/3485525">LXM paper</a> | Requires Java 17 or later (*) |
| Drand48 | <a href="https://github.com/A-Herzog/Warteschlangensimulator/blob/master/SimSystem/src/main/java/mathtools/distribution/tools/Drand48.java">Implementation</a> | <a href="https://en.wikipedia.org/wiki/Linear_congruential_generator">Wikipedia</a> | LCG, not using the lower bits of internal state |
| Drand48Mix | <a href="https://github.com/A-Herzog/Warteschlangensimulator/blob/master/SimSystem/src/main/java/mathtools/distribution/tools/Drand48Mix.java">Implementation</a> | <a href="https://en.wikipedia.org/wiki/Linear_congruential_generator">Wikipedia</a> | Drand48 + Mix function from L32X64Mix (*) |

(*) = Not supported in version 6.0; will be supported in version 6.1.

The generatores marked as "requires Java 17 or later" are loaded via reflection. This means Warteschlangensimulator itself is still compatible to Java 11. If using Java 11 the generatores marked as "requires Java 17 or later" are not available.

More information on pseudo random number generators: [List of random number generators](https://en.wikipedia.org/wiki/List_of_random_number_generators).
