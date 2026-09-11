This page contains information about how to troubleshoot module 06.

**Q1. 06c returns "vmeQTL list 1 is not updated, please redownload it"**
We have uploaded the latest version of vmeQTL list 1 on Sep 8th 2026. Please run the code below to redownload vmeQTL list1 and process DNA methylation data.
'''
sftp -P 2222 -oIdentityFile=$key ${sftp_username}@${sftp_address}:/sftp/vmeQTL_resources <<EOF
get vmeQTL_list1.txt
EOF
mv vmeQTL_list1.txt ${scripts_directory}/resources/methylation/vmeQTL

${R_directory}Rscript ${scripts_directory}/resources/methylation/vmeQTL_process_tabfile_phase2_cisCpGs.R \
    ${untransformed_methylation_adjusted_pcs}.RData \
    ${meth_vmeQTL_directory}/vmeQTL_phase2/adjustcovs_cpg_phase2_cisCpGs_chr \
    ${vmeQTL_list1} \
    TRUE
'''
Please run 06c now.

**Q2. 06e took too many resources and running time**

**Q3. Can I adapt module 06 scripts into array jobs?**