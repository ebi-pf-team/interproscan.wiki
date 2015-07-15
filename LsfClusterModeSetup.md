## InterProScan.properties file

**cpu options for parallel processing:**<br>
#hmmer cpu options for the different jobs<br>
hmmer3.hmmsearch.cpu.switch.pfama=--cpu 2<br>
hmmer3.hmmsearch.cpu.switch.tigrfam=--cpu 2<br>
hmmer3.hmmsearch.cpu.switch.gene3d=--cpu 2<br>
hmmer3.hmmsearch.cpu.switch.superfamily=--cpu 2<br>
hmmer2.hmmpfam.cpu.switch.smart=--cpu 2<br>
hmmer2.hmmpfam.cpu.switch.pirsf=--cpu 2<br>

#blastall cpu options<br>
blastall.cpu.switch.pirsf=-a 2<br>
<br>
#panther binary cpu options (for blastall and hmmsearch)<br>
panther.binary.cpu.switch=-c 2<br>
<br>
#Master/Stand alone embedded workers<br>
#number of embedded workers a master process can have<br>
number.of.embedded.workers=1<br>
maxnumber.of.embedded.workers=2<br>
<br>
#number of embedded workers for the workers<br>
worker.number.of.embedded.workers=2<br>
worker.maxnumber.of.embedded.workers=4<br>
<br>
#Grid submission commands (e.g. LSF bsub or SGE qsub) for starting remote workers<br>
#commands the master uses to start new remote workers<br>
grid.master.submit.command=bsub -q production-rh6 -n 8,16<br>
grid.master.submit.high.memory.command=bsub -q production-rh6 -M 8192 -n 8,16<br>
<br>
#commands a worker uses to start new remote workers<br>
grid.worker.submit.command=bsub -q production-rh6  -n 8,16<br>
grid.worker.submit.high.memory.command=bsub -q production-rh6 -M 8192 -n 8,16<br>
<br>
# command to start a new worker (new jvm)<br>
worker.command=java -Xms32m -Xmx2048m -jar interproscan-5.jar<br>
# This may be identical to the worker.command argument above, however you may choose to select<br>
# a machine with a much larger available memory, for use when a StepExecution fails.<br>
worker.high.memory.command=java -Xms32m -Xmx2048m -jar interproscan-5.jar<br>

# max number of connections to the master<br>
master.maxconsumers=120<br>

#number of connections to the worker<br>
worker.maxconsumers=32<br>

#throttled network?<br>
grid.throttle=true<br>

# max number of jobs a tier 1 worker is allowed on its queue<br>
worker.maxunfinished.jobs=64<br>

#network tier depth<br>
max.tier.depth=4<br>

#grid jobs limit : number of jobs you are allowed to run on the cluster<br>
grid.jobs.limit=512<br>
<br>
<h2>Complete copy</h2>
# This is the InterProScan configuration file<br>
<br>
##<br>
## Temporary files and directory<br>
##<br>
# The text <a href='UNIQUE.md'>UNIQUE</a>, if present, will be replaced by a value unique to your running instance<br>
<br>
# Temporary files used by the analyses will be placed in directories here:<br>
temporary.file.directory.suffix=<a href='UNIQUE.md'>UNIQUE</a>
temporary.file.directory=temp/${temporary.file.directory.suffix}<br>
<br>
##<br>
## H2 database<br>
##<br>
# The H2 database is copied by the standalone version of interproscan<br>
i5.h2.database.original.location=work/template/interpro.zip<br>
# LOCK_TIMEOUT: Sets the lock timeout (in milliseconds) for the current session<br>
i5.database.connection.url=jdbc:h2:mem:interpro;LOCK_TIMEOUT=10000000<br>
<br>
##<br>
## binary paths<br>
##<br>
# Configure the version of perl to use when running member databases perl binaries<br>
perl.command=perl<br>
<br>
# Binary file locations<br>
binary.hmmer3.hmmscan.path=bin/hmmer/hmmer3/hmmscan<br>
binary.hmmer3.hmmsearch.path=bin/hmmer/hmmer3/hmmsearch<br>
binary.hmmer2.hmmsearch.path=bin/hmmer/hmmer2/hmmsearch<br>
binary.hmmer2.hmmpfam.path=bin/hmmer/hmmer2/hmmpfam<br>
binary.fingerprintscan.path=bin/prints/fingerPRINTScan<br>
binary.coils.path=bin/coils/ncoils<br>
domainfinder3.path=bin/gene3d/DomainFinder3<br>
binary.prodom.2006.1.prodomblast3i.pl.path=bin/prodom/2006.1/ProDomBlast3i.pl<br>
# Note: Correct prosite binary distribution for your platform can be downloaded: <a href='ftp://ftp.expasy.org/databases/prosite/tools/ps_scan/'>ftp://ftp.expasy.org/databases/prosite/tools/ps_scan/</a>
binary.prosite.psscan.pl.path=bin/prosite/ps_scan.pl<br>
binary.prosite.pfscan.path=bin/prosite/pfscan<br>
binary.panther.path=bin/panther/7.0/pantherScore.pl<br>
binary.panther.perl.lib.dir=bin/panther/7.0/lib<br>
binary.superfamily.1.75.ass3.pl.path=bin/superfamily/1.75/ass3_single_threaded.pl<br>
binary.blastall.2.2.6.path=bin/blast/2.2.6/blastall<br>
binary.blast.2.2.19.path=bin/blast/2.2.19<br>
binary.getorf.path=bin/nucleotide/getorf<br>
# Note: SignalP binary not distributed with InterProScan 5, please install separately e.g. in bin/signalp/4.0/signalp<br>
binary.signalp.4.0.path=<br>
# Note: TMHMM binary not distributed with InterProScan 5, please install separately e.g. in bin/tmhmm/2.0c/decodeanhmm<br>
binary.tmhmm.path=<br>
# Note: Phobius binary not distributed with InterProScan 5, please install separately e.g. in bin/phobius/1.01/phobius.pl<br>
binary.phobius.pl.path.1.01=<br>
<br>
##<br>
##  Member database model / data file locations (alphabetically sorted)<br>
##<br>
# Member database model / data file locations (alphabetically sorted)<br>
coils.new_coil.mat.path.2.2=data/coils/2.2/new_coil.mat<br>
gene3d.hmm.path.3.5.0=data/gene3d/3.5.0/gene3d_classified.hmm<br>
gene3d.model2sf_map.path.3.5.0=data/gene3d/3.5.0/model_to_family_map.csv<br>
hamap.profile.models.path.201311.27=data/hamap/201311.27/hamap.prf<br>
# It is IMPORTANT to set this temporary directory to a directory on LOCAL disk -<br>
# network IO will slow the panther analysis down considerably.<br>
panther.temporary.file.directory=/tmp/<br>
panther.models.dir.8.1=data/panther/8.1/model<br>
Pfam-A.hmm.path.27.0=data/pfam/27.0/Pfam-A.hmm<br>
Pfam-A.seed.path.27.0=data/pfam/27.0/Pfam-A.seed<br>
Pfam-A.hmm.path.26.0=data/pfam/26.0/Pfam-A.hmm<br>
Pfam-A.seed.path.26.0=data/pfam/26.0/Pfam-A.seed<br>
Pfam-C.path.27.0=data/pfam/27.0/Pfam-C<br>
pirsf.hmm.bin.path.2.84=data/pirsf/2.84/sf_hmm.bin<br>
pirsf.hmm.subf.bin.path.2.84=data/pirsf/2.84/sf_hmm_subf.bin<br>
pirsf.hmm.path.2.84=data/pirsf/2.84/sf_hmm<br>
pirsf.hmm.subf.path.2.84=data/pirsf/2.84/sf_hmm_subf<br>
pirsf.dat.path.2.84=data/pirsf/2.84/pirsf.dat<br>
pirsf.sf.tb.path.2.84=data/pirsf/2.84/sf.tb<br>
pirsf.sf.seq.path.2.84=data/pirsf/2.84/sf.seq<br>
prints.kdat.path.42.0=data/prints/42.0/prints42_0.kdat<br>
prints.pval.path.42.0=data/prints/42.0/prints.pval<br>
prints.hierarchy.path.42.0=data/prints/42.0/FingerPRINTShierarchy.db<br>
prodom.ipr.path.2006.1=data/prodom/2006.1/prodom.ipr<br>
prosite.models.path.20.97=data/prosite/20.97/prosite.dat<br>
prosite.evaluator.models.path.20.97=data/prosite/20.97/evaluator.dat<br>
signalp.4.0.perl.library.dir=bin/signalp/4.0/lib<br>
# Note: Smart overlapping and threshold files not distributed with InterProScan 5, please install separately e.g. in data/smart/6.2<br>
smart.hmm.path.6.2=data/smart/6.2/smart.HMMs<br>
smart.hmm.bin.path.6.2=data/smart/6.2/smart.HMMs.bin<br>
smart.overlapping.path.6.2=<br>
smart.threshold.path.6.2=<br>
superfamily.hmm.path.3.0=data/superfamily/1.75/hmmlib_1.75<br>
superfamily.self.hits.path.1.75=data/superfamily/1.75/self_hits.tab<br>
superfamily.cla.path.1.75=data/superfamily/1.75/dir.cla.scop.txt_1.75<br>
superfamily.model.tab.path.1.75=data/superfamily/1.75/model.tab<br>
superfamily.pdbj95d.path.1.75=data/superfamily/1.75/pdbj95d<br>
tigrfam.hmm.path.13.0=data/tigrfam/13.0/TIGRFAMs_13.0_HMM.LIB<br>
# Note: TMHMM model files not distributed with InterProScan 5, please install separately e.g. in data/tmhmm/2.0/TMHMM2.0.model<br>
tmhmm.model.path=<br>
<br>
##<br>
## cpu options for parallel processing<br>
##<br>
<br>
#hmmer cpu options for the different jobs<br>
hmmer3.hmmsearch.cpu.switch.pfama=--cpu 2<br>
hmmer3.hmmsearch.cpu.switch.tigrfam=--cpu 2<br>
hmmer3.hmmsearch.cpu.switch.gene3d=--cpu 2<br>
hmmer3.hmmsearch.cpu.switch.superfamily=--cpu 2<br>
<br>
hmmer2.hmmpfam.cpu.switch.smart=--cpu 2<br>
hmmer2.hmmpfam.cpu.switch.pirsf=--cpu 2<br>
<br>
#blastall cpu options<br>
blastall.cpu.switch.pirsf=-a 2<br>
<br>
#panther binary cpu options (for blastall and hmmsearch)<br>
panther.binary.cpu.switch=-c 2<br>
<br>
##<br>
## max number of proteins per analysis batch<br>
##<br>
# These values control the maximum number of proteins put through<br>
# an analysis in one go - different algorithms have different optimum values.<br>
# Note that if you suffer from out of memory errors, reducing these values<br>
# will almost certainly help, but may reduce the speed of analysis.<br>
analysis.max.sequence.count.SIGNALP=100<br>
analysis.max.sequence.count.TMHMM=100<br>
analysis.max.sequence.count.PANTHER=100<br>
analysis.max.sequence.count.SMART=50<br>
analysis.max.sequence.count.TIGRFAM_9=50<br>
analysis.max.sequence.count.TIGRFAM_10=100<br>
analysis.max.sequence.count.GENE3D=50<br>
analysis.max.sequence.count.PRINTS=100<br>
analysis.max.sequence.count.PROSITE_PROFILES=100<br>
analysis.max.sequence.count.PROSITE_PATTERNS=100<br>
analysis.max.sequence.count.PIRSF=50<br>
analysis.max.sequence.count.PRODOM=100<br>
analysis.max.sequence.count.SSF=50<br>
analysis.max.sequence.count.PIRSFBLAST=100<br>
analysis.max.sequence.count.HAMAP=100<br>
analysis.max.sequence.count.PFAM_A=100<br>
analysis.max.sequence.count.PFAM_B=100<br>
analysis.max.sequence.count.COILS=100<br>
analysis.max.sequence.count.COMPARA=100<br>
analysis.max.sequence.count.PHOBIUS=100<br>
<br>
##<br>
##  General settings<br>
##<br>
<br>
# If multiple hosts are sharing the same file system, a delay may be required to<br>
# avoid stale NFS handles<br>
# nfs.delay.milliseconds=0<br>
<br>
# Instructs I5 to completely clean up after itself - leave set to true.<br>
delete.temporary.directory.on.completion=true<br>
<br>
##<br>
## Broker TCP Connection<br>
##<br>
<br>
# A list of TCP ports that should not be used for messaging. (Apart from this, only ports > 1024 and < 65535 will be used.)<br>
tcp.port.exclusion.list=3879,3878,3881,3882<br>
<br>
##<br>
##  precalculated match lookup service<br>
##<br>
# By default, if the sequence already has matches available from the EBI, this service will look them<br>
# up for you.  Note - at present it will always return all the available matches, ignoring any -appl options<br>
# set on the command line.<br>
precalculated.match.lookup.service.url=<a href='http://www.ebi.ac.uk/interpro/match-lookup'>http://www.ebi.ac.uk/interpro/match-lookup</a>

#proxy set up<br>
precalculated.match.lookup.service.proxy.host=<br>
precalculated.match.lookup.service.proxy.port=<br>
<br>
<br>
##<br>
## getorf configuration for nucleic acid sequences<br>
##<br>
# the following are roughly the times getorf takes to find sequences of open reading frames (ORFs) in n nucleotide sequences<br>
#number of sequences -> approx. time it takes in our tests<br>
#        600000 -> 10 minutes<br>
#        3600000 -> 1 hour<br>
#        7200000 -> 2 hours<br>
#        43200000 -> 12 hours<br>
<br>
# JOB: jobLoadNucleicAcidSequence<br>
getorf.minsize=50<br>
<br>
##<br>
## Output format<br>
##<br>
# TRUE by default, which means all generated graphical output documents (only SVG at the moment) will be archived (using the Linux command tar).<br>
# This simple switch allows you to switch the archive mode off (simply set it to FALSE).<br>
archiveSVGOutput=true<br>
<br>
##<br>
## Master/Stand alone embedded workers<br>
##<br>
<br>
# Set the number of embedded workers to the number of processors that you would like to employ<br>
# on the machine you are using to run InterProScan.<br>
#number of embedded workers  a master process can have<br>
number.of.embedded.workers=1<br>
maxnumber.of.embedded.workers=2<br>
<br>
##<br>
## Distributed mode (Cluster mode)<br>
##<br>
<br>
#grid name<br>
grid.name=lsf<br>
#grid.name=other-cluster<br>
<br>
#project name for this run  - use user.digest<br>
user.digest=i5GridRun<br>
<br>
#grid jobs limit : number of jobs you are allowed to run on the cluster<br>
grid.jobs.limit=512<br>
<br>
<br>
#time between each bjobs or qstat command to check the status of jobs on the cluster<br>
grid.check.interval.seconds=120<br>
<br>
#allow master interproscan to run binaries ()<br>
master.can.run.binaries=true<br>
<br>
#deal with unknown step states<br>
recover.unknown.step.state=false<br>
<br>
#Grid submission commands (e.g. LSF bsub or SGE qsub) for starting remote workers<br>
#commands the master uses to start new remote workers<br>
grid.master.submit.command=bsub -q production-rh6 -n 8,16<br>
grid.master.submit.high.memory.command=bsub -q production-rh6 -M 8192 -n 8,16<br>
<br>
#commands a worker uses to start new remote workers<br>
grid.worker.submit.command=bsub -q production-rh6 -n 8,16<br>
grid.worker.submit.high.memory.command=bsub -q production-rh6 -M 8192 -n 8,16<br>
<br>
# command to start a new worker (new jvm)<br>
worker.command=java -Xms32m -Xmx2048m -jar interproscan-5.jar<br>
# This may be identical to the worker.command argument above, however you may choose to select<br>
# a machine with a much larger available memory, for use when a StepExecution fails.<br>
worker.high.memory.command=java -Xms32m -Xmx2048m -jar interproscan-5.jar<br>
<br>
# Set the number of embedded workers to the number of processors that you would like to employ<br>
# on the node machine on which the worker will run.<br>
#number of embedded workers in a remote worker<br>
worker.number.of.embedded.workers=2<br>
worker.maxnumber.of.embedded.workers=4<br>
<br>
# max number of connections to the master<br>
master.maxconsumers=120<br>
<br>
#number of connections to the worker<br>
worker.maxconsumers=32<br>
<br>
#throttled network?<br>
grid.throttle=true<br>
<br>
# max number of jobs a tier 1 worker is allowed on its queue<br>
worker.maxunfinished.jobs=64<br>
<br>
#network tier depth<br>
max.tier.depth=4<br>
<br>
# Active MQ JMS broker temporary data directory<br>
jms.broker.temp.directory=activemq-data/localhost/tmp_storage
