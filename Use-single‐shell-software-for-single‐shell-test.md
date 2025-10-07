The single-shell software, [dMRIharmonization](https://github.com/pnlbwh/dMRIharmonization), considers b-value mapped and resampled outputs when computing statistics:

<details><summary>Log</summary>

```
 Reference site
See dMRIharmonization/lib/tests/connectom_prisma/template/TemplateToMNI_CONNECTOM_ANTs.log for details of registration
Warping dMRIharmonization/lib/tests/connectom_prisma/connectom/A/dwi_A_connectom_st_b1200_bmapped_resampled.nii.gz diffusion measures to standard space
Warping dMRIharmonization/lib/tests/connectom_prisma/connectom/B/dwi_B_connectom_st_b1200_bmapped_resampled.nii.gz diffusion measures to standard space
Warping dMRIharmonization/lib/tests/connectom_prisma/connectom/C/dwi_C_connectom_st_b1200_bmapped_resampled.nii.gz diffusion measures to standard space


 Target site before harmonization
See dMRIharmonization/lib/tests/connectom_prisma/template/TemplateToMNI_PRISMA_ANTs.log for details of registration
Warping dMRIharmonization/lib/tests/connectom_prisma/prisma/A/dwi_A_prisma_st_b1200.nii.gz diffusion measures to standard space
Warping dMRIharmonization/lib/tests/connectom_prisma/prisma/B/dwi_B_prisma_st_b1200.nii.gz diffusion measures to standard space
Warping dMRIharmonization/lib/tests/connectom_prisma/prisma/C/dwi_C_prisma_st_b1200.nii.gz diffusion measures to standard space
See dMRIharmonization/lib/tests/connectom_prisma/template/dwi_A_prisma_st_b1200_FA_ToMNI__ANTs.log for details of registration
See dMRIharmonization/lib/tests/connectom_prisma/template/dwi_C_prisma_st_b1200_FA_ToMNI__ANTs.log for details of registration
See dMRIharmonization/lib/tests/connectom_prisma/template/dwi_B_prisma_st_b1200_FA_ToMNI__ANTs.log for details of registration


 Target site after harmonization
Warping dMRIharmonization/lib/tests/connectom_prisma/prisma/A/harmonized_dwi_A_prisma_st_b1200_bmapped_resampled.nii.gz diffusion measures to standard space
Warping dMRIharmonization/lib/tests/connectom_prisma/prisma/B/harmonized_dwi_B_prisma_st_b1200_bmapped_resampled.nii.gz diffusion measures to standard space
Warping dMRIharmonization/lib/tests/connectom_prisma/prisma/C/harmonized_dwi_C_prisma_st_b1200_bmapped_resampled.nii.gz diffusion measures to standard space
See dMRIharmonization/lib/tests/connectom_prisma/template/harmonized_dwi_A_prisma_st_b1200_bmapped_resampled_FA_ToMNI__ANTs.log for details of registration
See dMRIharmonization/lib/tests/connectom_prisma/template/harmonized_dwi_B_prisma_st_b1200_bmapped_resampled_FA_ToMNI__ANTs.log for details of registration
See dMRIharmonization/lib/tests/connectom_prisma/template/harmonized_dwi_C_prisma_st_b1200_bmapped_resampled_FA_ToMNI__ANTs.log for details of registration
```

</details>

<img width="640" height="480" alt="Image" src="https://github.com/user-attachments/assets/a7137b44-7bba-4570-b07a-78de2e7bf9b6" />


---


But multi-shell-dMRIharmonization does not consider b-value mapped and resampled outputs when computing statistics:

<details><summary>Log</summary>

```
 Reference site
See multi-shell-dMRIharmonization/lib/tests/connectom_prisma/template-multi/TemplateToMNI_CONNECTOM_ANTs.log for details of registration
Warping multi-shell-dMRIharmonization/lib/tests/connectom_prisma/connectom/A/dwi_A_connectom_st_b1200.nii.gz diffusion measures to standard space
Warping multi-shell-dMRIharmonization/lib/tests/connectom_prisma/connectom/B/dwi_B_connectom_st_b1200.nii.gz diffusion measures to standard space
Warping multi-shell-dMRIharmonization/lib/tests/connectom_prisma/connectom/C/dwi_C_connectom_st_b1200.nii.gz diffusion measures to standard space


 Target site before harmonization
See multi-shell-dMRIharmonization/lib/tests/connectom_prisma/template-multi/TemplateToMNI_PRISMA_ANTs.log for details of registration
Warping multi-shell-dMRIharmonization/lib/tests/connectom_prisma/prisma/A/dwi_A_prisma_st_b1200.nii.gz diffusion measures to standard space
Warping multi-shell-dMRIharmonization/lib/tests/connectom_prisma/prisma/B/dwi_B_prisma_st_b1200.nii.gz diffusion measures to standard space
Warping multi-shell-dMRIharmonization/lib/tests/connectom_prisma/prisma/C/dwi_C_prisma_st_b1200.nii.gz diffusion measures to standard space
See multi-shell-dMRIharmonization/lib/tests/connectom_prisma/template-multi/dwi_A_prisma_st_b1200_FA_ToMNI_ANTs.log for details of registration
See multi-shell-dMRIharmonization/lib/tests/connectom_prisma/template-multi/dwi_B_prisma_st_b1200_FA_ToMNI_ANTs.log for details of registration
See multi-shell-dMRIharmonization/lib/tests/connectom_prisma/template-multi/dwi_C_prisma_st_b1200_FA_ToMNI_ANTs.log for details of registration


 Target site after harmonization
Warping multi-shell-dMRIharmonization/lib/tests/connectom_prisma/prisma/A/harmonized_dwi_A_prisma_st_b1200.nii.gz diffusion measures to standard space
Warping multi-shell-dMRIharmonization/lib/tests/connectom_prisma/prisma/B/harmonized_dwi_B_prisma_st_b1200.nii.gz diffusion measures to standard space
Warping multi-shell-dMRIharmonization/lib/tests/connectom_prisma/prisma/C/harmonized_dwi_C_prisma_st_b1200.nii.gz diffusion measures to standard space
See multi-shell-dMRIharmonization/lib/tests/connectom_prisma/template-multi/harmonized_dwi_A_prisma_st_b1200_FA_ANTs.log for details of registration
See multi-shell-dMRIharmonization/lib/tests/connectom_prisma/template-multi/harmonized_dwi_B_prisma_st_b1200_FA_ANTs.log for details of registration
See multi-shell-dMRIharmonization/lib/tests/connectom_prisma/template-multi/harmonized_dwi_C_prisma_st_b1200_FA_ANTs.log for details of registration
```

</details>

<img width="640" height="480" alt="Image" src="https://github.com/user-attachments/assets/59239b05-7204-4a7b-a69f-7e056f8efb31" />

---

This is by [design](https://github.com/pnlbwh/multi-shell-dMRIharmonization?tab=readme-ov-file#preprocessing). Hence, the latter's test results are not as good as the former's. Therefore, when b-value mapping and/or resampling is required, you should use the legacy single-shell [dMRIharmonization](https://github.com/pnlbwh/dMRIharmonization).