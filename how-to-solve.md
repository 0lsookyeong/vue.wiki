# 1 . npm install 오류

soo@sooui-MacBookAir soosTodo % npm install --save vue-router
npm ERR! code ERESOLVE
npm ERR! ERESOLVE unable to resolve dependency tree
npm ERR!
npm ERR! While resolving: todo@1.0.0
npm ERR! Found: vue@2.7.14
npm ERR! node_modules/vue
npm ERR!   vue@"^2.5.11" from the root project
npm ERR!
npm ERR! Could not resolve dependency:
npm ERR! peer vue@"^3.2.0" from vue-router@4.1.6
npm ERR! node_modules/vue-router
npm ERR!   vue-router@"*" from the root project
npm ERR!
npm ERR! Fix the upstream dependency conflict, or retry
npm ERR! this command with --force or --legacy-peer-deps
npm ERR! to accept an incorrect (and potentially broken) dependency resolution.
npm ERR!
npm ERR!
npm ERR! For a full report see:
npm ERR! /Users/soo/.npm/_logs/2023-03-19T09_02_27_121Z-eresolve-report.txt

npm ERR! A complete log of this run can be found in:
npm ERR!     /Users/soo/.npm/_logs/2023-03-19T09_02_27_121Z-debug-0.log

# 1.1 해결방법

Cause of the problem:
vue-router installs the latest version by default. If you use vue2, an error will be reported.
Solution:
npm i vue-router@3 -S


# 1.2 적용
soo@sooui-MacBookAir soosTodo % npm i vue-router@3 -S

npm WARN deprecated stable@0.1.8: Modern JS already guarantees Array#sort() is a stable sort, so this library is deprecated. See the compatibility table on MDN: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort#browser_compatibility

added 423 packages, removed 335 packages, changed 2 packages, and audited 1386 packages in 17s

123 packages are looking for funding
  run `npm fund` for details

63 vulnerabilities (1 low, 44 moderate, 15 high, 3 critical)

To address issues that do not require attention, run:
  npm audit fix

To address all issues (including breaking changes), run:
  npm audit fix --force

Run `npm audit` for details.