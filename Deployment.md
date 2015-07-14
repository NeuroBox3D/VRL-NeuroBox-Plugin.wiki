# General information

The VRL Plugins for the current *N*euro*B*ox *r*e*l*ea*s*e (*nbrls* following) are deployed for now to /home/gitrepos/NeuroBox-Releases on Quadruped within a single tar ball and md5 checksum.
**Naming convention:**
* neurobox-v0.1-ff (ff stands for feature freeze)
* neurobox-v0.1 (final release)
***

Note: This are the release builds - one can find the development versions on Jenkins in the build artifacts for HEAD revision builds of the plugins (SVN head UG and GIT master branches for the VRL Java Projects).

# Steps to obtain the current *nbrls*:

1. Get access to `Quadruped` (_kindly_ ask M. Lampe if you have no user account on Quadruped)
2. Chdir to `/home/gitrepos/NeuroBox-Releases/` and pick the `neurobox-v0.1-ff.tar.bz2` and `neurobox-v0.1-ff.tar.bz2.md5` for instance - copy e. g. by scp.
3. Verify integrity by `md5sum -c neurobox-v0.1-ff.tar.bz2.md5` - should return OK (alternatively compare manually the hashes)

# Further steps

Deployment to NeuroBox website by sftp and password protect binaries?
