Welcome to the StatGen_practicals wiki!
# Prepare the data and software

## Step1. Download the matched version of GCTA and SMR
### a. Download
[GCTA](https://yanglab.westlake.edu.cn/software/gcta/#Download)
[SMR](https://yanglab.westlake.edu.cn/software/smr/#Download)
For **Mac chip** please choose the "arm64" version.
### b. Unzip (and pass the permission of Mac)

## Step2. Download the R and R studio
### a. Download
[R](https://cran.rstudio.com/)
[R studio](https://posit.co/download/rstudio-desktop/)
### b. Open the R studio and install the following R packages
`install.packages("data.table") # for faster input and output`
`install.packages("CMplot") # for Manhattan plot`
`library(data.table)`
`library(CMplot)`

## Step3. Open the terminal and download the datasets
For Mac,
For Windows,
`git clone https://github.com/RL-m/StatGen_practicals.git # clone a "StatGen_practicals"folder to the current address`

## Step4. Organize the target folder
Get your current address
`pwd`
Usually, it is "/Users/yourname" for Mac and "" for Windows
Enter the target folder
`cd StatGen_practicals`
Move the downloaded GCTA software into the target folder
`mv /Where/you/download/gcta ./gcta`
Move the downloaded SMR software into the target folder
`mv /Where/you/download/smr ./smr`
Make sure the GCTA is able to run
'.1/gcta`

If the GCTA is running normally, the following message will show up.

<img width="574" alt="Screenshot 2025-07-08 at 22 54 07" src="https://github.com/user-attachments/assets/674929a3-b57a-4bd3-b77a-6de7ca0ee6a6" />

Make sure the SMR is able to run
`./smr`

<img width="482" alt="image" src="https://github.com/user-attachments/assets/1abd00bb-6f5c-4e51-aa29-e22a7af49f9b" />


# Practice1. Simulate a GWAS data
`setwd("/Your/address/StatGen_practicals") # enter the target folder in R`

`system("tar -xzvf 1kgp3_EUR.hg38.hp3.tar.gz") # unpack the genotype files`

`bim <- fread("1kgp3_EUR.hg38.hp3.bim",col.names=c("CHR","SNP","MOL","POS","A1","A2"), colClasses=c(rep("character",6))) # read genotype file`

`head(bim)`
<img width="252" alt="Screenshot 2025-07-09 at 08 41 02" src="https://github.com/user-attachments/assets/c006d869-3ce0-41ff-96dc-c08a3737f786" />

`snpList <- sample(bim$SNP,5) # randomly select 5 causal variants with non-zero effect sizes on the phenotype`

`fwrite(as.data.frame(snpList),"test.snplist",row.names=F,col.names=F,quote=F) # write the snp list into a text file`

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


