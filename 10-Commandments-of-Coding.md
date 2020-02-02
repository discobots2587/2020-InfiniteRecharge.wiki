# 10 Commandments of Coding
Shamelessly inspired by the [internet](https://www.quora.com/What-would-be-the-ten-commandments-for-programmers), listed below are the 10 principles we should keep in mind when coding (6-9 don't apply to us as much)
1. Comment your code. It will help you and your teammates in the future. Particularly what the code is trying to do and what's the reason/history behind it.
   * NOTE: It's better to have self-documenting code first though! Only comment when things are unclear from reading the code itself!
2. Update your comment when you change your code.
   * Especially applies to "TODO" comments
3. Keep your code simple and readable.
   * All commits MUST be 100 lines added or less. It will also make the commit message easier to summarize.
4. Reuse your code. Avoid copy-paste code.
   * This especially applies to referring to last year's code, as we have learned the lesson from 1/15's NullPointerException bug.
5. Use common sense. For example, just because you know DRY principle doesn't mean you need to write 300 one-liner methods and make the call graph really deep without any purpose.
   * YUP
6. Be defensive. Assume the caller will give you any kind of random edge case input.
   * This doesn't apply to us as much given the scope of our code.
7. Log any strange behavior in your code. But use different level of logging appropriately. Don't spam your log.
   * We'll need to figure out how to log our code effectively for debug purposes
8. Create "backdoor" way to debug your code OR to fix data in production. There will be some situation where you wish you can do stuff in production but can't. So always be prepared.
   * This doesn't apply to us as much given the scope of our code.
9. Add some ways to measure the performance of your code. Ex: number of calls, latency, num of errors, etc. This is useful for debugging purposes.
   * This mainly applies to things that updates/runs often like Camera/Vision code, logging code, and Dashboard code. Not worried about most of our Command-based programming constructs since they are tiny in scope.
10. Last but not least. Test your code well and test often.
    * YES, YES, YES. All commits must compile and be tested at least some way.