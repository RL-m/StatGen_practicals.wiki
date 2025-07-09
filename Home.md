Welcome to the StatGen_practicals wiki!
# Prepare the data and software

## Step1. Download the matched version of GCTA and SMR


## Step2. Download the R and R studio

Open the R studio and install the following R packages
`install.packages("data.table")
install.packages("CMplot")`
Make sure these packages are able to be used:
`library(data.table)
library(CMplot)`

## Step3. Open the terminal and download the datasets
`git clone https://github.com/RL-m/StatGen_practicals.git`

## Step4. Organize the target folder
`pwd # this command shows your current address
cd StatGen_practicals # enter the target folder
mv /Download/gcta ./gcta # move the downloaded GCTA software into the target folder
mv /Download/smr ./smr # move the downloaded SMR software into the target folder
./gcta # make sure the GCTA is able to run`
If the GCTA is running normally...
<img width="574" alt="Screenshot 2025-07-08 at 22 54 07" src="https://github.com/user-attachments/assets/674929a3-b57a-4bd3-b77a-6de7ca0ee6a6" />
Make sure things are the same for the SMR software.

# Practice1. Simulate a GWAS data
`# sample causal variants #
setwd("/Users/maruilei/Desktop/StatGen_practicals/test")
library(data.table)
bim <- fread("1kgp3_EUR.hg38.hp3.bim",col.names=c("CHR","SNP","MOL","POS","A1","A2"), colClasses=c(rep("character",6)))
snpList <- sample(bim$SNP,5)
fwrite(as.data.frame(snpList),"test.snplist",row.names=F,col.names=F,quote=F)
# gcta simulate phenotype # (22 sec)
system("./gcta --bfile 1kgp3_EUR.hg38.hp3 --simu-qt --simu-causal-loci test.snplist --simu-hsq 0.2 --out test")
# gcta compute grm # (21 sec)
system("./gcta --bfile 1kgp3_EUR.hg38.hp3 --make-grm --out test")
# gcta REML calculate heritability # (0.15 sec)
system("./gcta --grm test --pheno test.phen --reml --out test")
# gcta calculate PCA # (0.15 sec)
system("./gcta --grm test --pca --out test")
# plot PCA results #
pc <- fread("test.eigenvec")
plot(pc$V3, pc$V4, xlab="PC1", ylab="PC2", col="red")


# gcta make sparse grm # (0 sec)
system("./gcta --grm test --make-bK-sparse 0.05 --out test")
# fastGWA # (9 sec)
system("./gcta --bfile 1kgp3.hg38.hp3 --grm-sparse test --fastGWA-mlm --pheno test.phen --out test")
# Manhattan plot # (3 minutes)
library(CMplot)
gwas.df<- fread("test.fastGWA",header=T)
plot.use <- as.data.frame(gwas.df[,c("SNP","CHR","POS","P")])
class(plot.use$CHR) <- "integer"
class(plot.use$POS) <- "integer"
class(plot.use$P) <- "numeric"
# draw and output #
CMplot(plot.use,type="p",plot.type="m",LOG10=TRUE,threshold=5e-8,threshold.lty=2,
       threshold.lwd=1, threshold.col="grey",amplify=TRUE,
       file.output=FALSE,verbose=TRUE,width=14,height=6,cex=0.8,band=0.5,
       col=c("#0073C2FF","#EFC000","#868686","#CD534C","#7AA6DC","#003C67","#8F7700","#3B3B3B","#A73030","#4A6990"))`


