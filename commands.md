COPY EINV_IM.PCR TO 'pcr.txt' with delimiter='|' and header=true;

COPY EINV_IM.PCR FROM 'pcr.txt' with delimiter='|' and header=true;