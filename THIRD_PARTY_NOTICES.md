# Third-party notices

The ISC license declared in `package.json` and reproduced in [LICENSE](LICENSE)
covers this project's own code. Dependencies retain their authors' copyrights
and upstream license terms.

The source tree references 136 dependency entries (including transitives)
in [package-lock.json](package-lock.json), but does not include the installed
dependency tree. The lockfile records the exact versions and registry tarball
URLs. The license files and copyright notices shipped in those exact upstream
packages are authoritative; a lockfile license label is only a summary.

If you distribute an artifact containing third-party packages (for example, a
container image), retain their applicable license texts, copyright notices,
disclaimers and any required NOTICE files. Include the notices with that
artifact, including those for any transitive or native components it contains.
This inventory does not replace those notices.

## Direct dependencies

| Package | Locked npm tarball | License |
| --- | --- | --- |
| `cors` | [2.8.5](https://registry.npmjs.org/cors/-/cors-2.8.5.tgz) | MIT |
| `dotenv` | [17.2.2](https://registry.npmjs.org/dotenv/-/dotenv-17.2.2.tgz) | BSD-2-Clause |
| `express` | [5.1.0](https://registry.npmjs.org/express/-/express-5.1.0.tgz) | MIT |
| `nodemon` | [3.1.10](https://registry.npmjs.org/nodemon/-/nodemon-3.1.10.tgz) | MIT |
| `pg` | [8.16.3](https://registry.npmjs.org/pg/-/pg-8.16.3.tgz) | MIT |
| `socket.io` | [4.8.1](https://registry.npmjs.org/socket.io/-/socket.io-4.8.1.tgz) | MIT |

All lockfile entries list MIT, ISC, BSD-2-Clause or BSD-3-Clause.
