# 📊 Access to the Inherited Retinal Diseases Dataset

The **Retinal Imaging Dataset** contains data from **391 individuals**, each providing a pair of eye images accompanied by corresponding labels. The cohort includes:  

- **158** cases with *Retinitis Pigmentosa* (**RP**)  
- **62** cases with *Stargardt Disease* (**STGD**)  
- **171** healthy individuals  

This dataset supports the development of deep learning models for a comprehensive understanding of inherited retinal diseases, as described in the study:  
**"Automated Diagnosis of the Different Types of Inherited Retinal Diseases Using Deep Learning Technique"**.

## 📋 Dataset Specification

- **Task:** Classification of inherited retinal diseases
- **Imaging modalities:** Color fundus photography (CFP) and infrared (IR) imaging
- **Source:** Iranian National Registry for Inherited Retinal Diseases (IRDReg®)
- **Classes:** Normal, retinitis pigmentosa (RP), and Stargardt disease (STGD)

## 🔬 Dataset Features

- **Paired imaging:** CFP and IR images are available for the same eye filenames.
- **Three diagnostic groups:** Images cover normal eyes, RP, and STGD.
- **Acquisition equipment:** The first study reports a Visucam Pro NM camera for CFP and Heidelberg Engineering equipment for IR.
- **Additional research data:** The self-supervised study reports unlabeled fundus images with eye-side information but without disease labels.

<p align="center">
  <img src="images/sample.png" alt="Fundus image examples for Normal, retinitis pigmentosa, and Stargardt classes" width="600"><br>
  <em>Fundus image examples from the study, grouped by diagnostic class.</em>
</p>

## 📊 Dataset Statistics

The local copy contains 782 images in each modality, organized into training and test splits. The counts below are per modality; fundus and IR files share the same filenames.

| Split | Normal | RP | Stargardt | Total |
|-------|-------:|---:|----------:|------:|
| Train | 284 | 250 | 86 | 620 |
| Test | 58 | 66 | 38 | 162 |
| Total | 342 | 316 | 124 | 782 |

There are 1,564 PNG files across both modalities. `final_label.csv` contains 782 rows with image filenames and Normal, RP, Stargardt, and Cataract label columns.

The self-supervised study also reports 5,844 unlabeled fundus images with eye-side information but without disease labels. Those images are not present in the local copy described here.

## 🗂️ Dataset Structure

```text
ird_dataset/
├── final_label.csv
└── 3Labels/
    ├── Fundos/
    │   ├── train/{Normal,RP,Stargardt}/
    │   ├── test/{Normal,RP,Stargardt}/
    │   ├── train.cache
    │   └── test.cache
    └── IR/
        ├── train/{Normal,RP,Stargardt}/
        ├── test/{Normal,RP,Stargardt}/
        ├── train.cache
        └── test.cache
```

---

## 💻 Code & Resources

Sample codes, experimental results, and pre-trained models are described as available in this repository:

**🔗 [ird_dataset repository](https://github.com/alikarimi120/ird_dataset)**

The first study evaluates single-modality CFP and IR classifiers as well as a multi-input MobileNetV2 model. The second investigates self-supervised pretraining using the additional unlabeled fundus images. The local train/test counts describe the files provided here and should not be assumed to reproduce every study's experimental split.

## 📥 How to Access

To request access to the Inherited Retinal Diseases Image Bank, please complete **one** of the following forms:

**🔗 [Access Request Form via RIOVS SBMU Portal](https://en.riovs.sbmu.ac.ir/Access-to-Inherited-Retinal-Diseases-Image-Bank)**

**🔗 [Access Request Form via Google Forms](https://forms.gle/2NsrLxojnDg7kphy5)**

## 🏥 Ethical Considerations

The studies report approval under ethics code **IR.SBMU.ORC.REC.1396.15**, and participants provided consent.

---

## 📜 Usage Policy

By accessing the dataset, you agree to:

✅ Use the dataset **solely for academic and non-commercial research purposes**

✅ Properly **cite the related publication** in any resulting research outputs

✅ **Not redistribute** the dataset to third parties without explicit permission

✅ Comply with all **ethical standards and regulations** regarding medical data usage

✅ Protect patient privacy and **not attempt to re-identify individuals**

---

## 📧 Official Contact

**Ali Karimi**

School of Electrical and Computer Engineering, College of Engineering, University of Tehran, Tehran, Iran

- 📧 **Email:** [aliiikarimi@ut.ac.ir](mailto:aliiikarimi@ut.ac.ir), [alikarimi120@gmail.com](mailto:alikarimi120@gmail.com)
- 🐙 **GitHub:** [@alikarimi120](https://github.com/alikarimi120)
- 💼 **LinkedIn:** [alikarimi120](https://www.linkedin.com/in/alikarimi120/)
- **Dataset contact:** [sabbaghi.opt@gmail.com](mailto:sabbaghi.opt@gmail.com)

## 📚 Citation

If you use this dataset in your research, please cite the following papers:

```bibtex
@article{jafarbeglou2025deep,
  title={A deep learning model for diagnosis of inherited retinal diseases},
  author={Jafarbeglou, Freshteh and Ahmadieh, Hamid and Soleimani, Farnaz and Karimi, Ali and Daftarian, Narsis and Fekri, Sahba and Motevasseli, Tahmineh and Naderan, Morteza and Kamali Doust Azad, Babak and Sheikhtaheri, Abbas and others},
  journal={Scientific Reports},
  volume={15},
  number={1},
  pages={22523},
  year={2025},
  publisher={Nature Publishing Group UK, London}
}

@article{karimi2025self,
  title={A self-supervised learning method for detection of retinitis pigmentosa and Stargardt disease},
  author={Karimi, Ali and Ahmadieh, Hamid and Sadeghi Tabrizi, Melika and Daftarian, Narsis and Farshian Abbasi, Ali and Fekri, Sahba and Ghattan Kashani, Hadi and Baghban Jaldian, Hemn and Yazdanpanah, Mahdi and Shariat Panahi, Masoud and others},
  journal={Scientific Reports},
  volume={15},
  number={1},
  pages={43306},
  year={2025},
  publisher={Nature Publishing Group UK, London}
}
```

## 📄 License

Academic use is permitted. For commercial use, please contact us for permission.
