ul [3:47 PM] 
@alandipert, @micha: guys, please remind your pure-javascript lib similar to javelin

alandipert [7:51 PM] 
@ul: perhaps you are thinking of https://github.com/adzerk-oss/splint.js

nha [8:35 PM] 
I am looking at splint right now. Would you mind explaining how `splint-export` differs from doing `(def ^:export ...)` ?

alandipert [8:46 PM] 
@nha: it has something to do with meeting the requirements of the javascript module formats, but i don't know more. it comes from mori, https://github.com/swannodette/mori/blob/master/src/mori/macros.clj#L19 on which splint is based

alandipert [8:47 PM]
hm, ok i think it exports every arity of a cljs function

nha [8:48 PM] 
It looks like it has something to do with arity yes, but I am quite sure `def ^:export` works as well with different arities when called from javascript. (edited)

alandipert [8:49 PM] 
i am open to a PR if you're interested in simplifying it

alandipert [8:49 PM]
the splint-export thing looks brittle and scary

alandipert [8:50 PM]
an even cooler but more ambitious project idea would be a boot task that packages the mori export machinery and lets one export any cljs namespace as a passable js module :simple_smile:

nha [8:53 PM] 
Well I won't touch it before understanding it. But I kinda like the idea of a boot task that (selectively) exports a cljs namespace.

nha [8:53 PM]
I'll keep it in the back of my mind :simple_smile:

nha [8:54 PM]
That could even be useful to export cljs.core to javascript (!)

nha [8:56 PM]
But I'll ask on #clojurescript what it does first. Thanks !

alandipert [9:01 PM] 
my pleasure!

nha [10:09 PM] 
@alandipert: after asking about that macro on #clojurescript, it appears it creates functions with different arities for performance reasons : https://github.com/swannodette/mori/wiki/Benchmarking

alandipert [10:21 PM] 
@nha: ah. we should remove it then

alandipert [10:22 PM]
at least in splint, it's much more important for it to be stable and to keep working with cljs that to be "performant" in some contrived sense

nha [10:28 PM] 
@alandipert: Well it shouldn’t break anything, it is kind of “opt-in” since you have to specify the arity (`method.f1`, `method.f2`…). Your call of course.

alandipert [10:29 PM] 
a few bad experiences with cljs regressions brought on by premature optimization color my thinking

alandipert [10:30 PM]
but i'm also loathe to change it because we use splint in our flagship UI which we're trying not to change much while we work on UI 2.0

alandipert [10:30 PM]
so, i probably won't ever update the cljs version in splint anyway because it will never be used together with another cljs library... so i suppose we should probably just leave it :simple_smile:

alandipert [10:30 PM]
thanks for looking into it though

nha [10:31 PM] 
Well thanks for helping me satisfy my curiosity :simple_smile:

alandipert [11:02 PM] 
my pleasure!