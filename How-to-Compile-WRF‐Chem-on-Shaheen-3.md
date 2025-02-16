To compile use compile_wrf_gnu.sh, or 
gogowrfchem_gnu
time ./compile -j 16 em_real 2>&1 | tee compile_em_real.log

Making chem_opt=100 works. Make sure that:
* Check J-Map is added chem/KPP/mechanisms/racm_soa_vbs_het/racm_soa_vbs_het.tuv.jmap
* tuv2wrf was properly added to module_phot_tuv.f90, i.e., that #include "tuv2wrf_jvals.inc" has the racm_soa_vbs_het case

Quick Diags:
* PHOT2 (o1d photolisys rate and reaction with water) should be non 0
* HO should be 10^-6, not 10^-8