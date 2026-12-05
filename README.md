<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/img/header-dark.svg" />
  <img src="assets/img/header-light.svg" width="100%" alt="Jesus Minjares, Embedded Software Engineer at Sandia National Laboratories" />
</picture>

<a href="mailto:jesusminjaresjr@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/jesusminjares"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<!-- <a href="https://jminjares4.github.io/Jesus-Minjares-Portfolio/"><img src="https://img.shields.io/badge/Portfolio-FF7139?style=flat&logo=githubpages&logoColor=white" alt="Portfolio" /></a> -->

</div>

<br/>

Hi, I'm Jesus. I write embedded software at Sandia National Laboratories, and outside of work I build my own boards, desktop tools and machine learning models. I'm working on an M.S. in Artificial Intelligence at UT Austin and learning Rust along the way.

```rust
/* jminjares4 GitHub Page */

/* Degree enumeration */
#[derive(Debug)]
enum Degree { ASEE, BSEE, MSCPE, MSAI,}

/* Contact data structure */
#[derive(Debug)]
struct Contact {
    email: String,
    linkedin: String,
    github: String,
}

/* Info data structure */
#[derive(Debug)]
struct Info {
    name: String,
    degree: Degree,
    contact: Contact
}

fn main () {
    /* Store data */
    let jminjares4 = Info {
        name: String::from("Jesus Minjares"),
        degree: Degree::MSAI,
        contact: Contact { 
                    email: String::from("jesusminjaresjr@gmail.com"), 
                    linkedin: String::from("https://www.linkedin.com/in/jesusminjares"),
                    github: String::from("https://github.com/jminjares4"), 
                },
    };
    /* Print data */
    println!("Info: {:?}", jminjares4);
}
```

<br/>

## Projects

<div align="center">

<a href="https://github.com/jminjares4/Crypto_ETF_Price_Prediction"><img src="https://github-stats-extended.vercel.app/api/pin/?username=jminjares4&repo=Crypto_ETF_Price_Prediction&bg_color=00000000&hide_border=true&title_color=2f81f7&icon_color=2f81f7&text_color=7d8590&description_lines_count=2" alt="Crypto_ETF_Price_Prediction" /></a>
<a href="https://github.com/jminjares4/Task-Bench"><img src="https://github-stats-extended.vercel.app/api/pin/?username=jminjares4&repo=Task-Bench&bg_color=00000000&hide_border=true&title_color=2f81f7&icon_color=2f81f7&text_color=7d8590&description_lines_count=2" alt="Task-Bench" /></a>
<a href="https://github.com/jminjares4/ESP32-Sensor-Data-Logger"><img src="https://github-stats-extended.vercel.app/api/pin/?username=jminjares4&repo=ESP32-Sensor-Data-Logger&bg_color=00000000&hide_border=true&title_color=2f81f7&icon_color=2f81f7&text_color=7d8590&description_lines_count=2" alt="ESP32-Sensor-Data-Logger" /></a>
<a href="https://github.com/jminjares4/Custom-NFC-Card"><img src="https://github-stats-extended.vercel.app/api/pin/?username=jminjares4&repo=Custom-NFC-Card&bg_color=00000000&hide_border=true&title_color=2f81f7&icon_color=2f81f7&text_color=7d8590&description_lines_count=2" alt="Custom-NFC-Card" /></a>

</div>

<br/>

## Stack

<b>Languages</b><br/>
<img src="https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black" alt="C" />
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white" alt="C++" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=FFD43B" alt="Python" />
<img src="https://img.shields.io/badge/Rust-B7410E?style=flat&logo=rust&logoColor=white" alt="Rust" />
<img src="https://img.shields.io/badge/VHDL-4B0082?style=flat" alt="VHDL" />
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white" alt="Java" />
<br/><br/>
<b>Embedded</b><br/>
<img src="https://img.shields.io/badge/ARM_Cortex--M-0091BD?style=flat&logo=arm&logoColor=white" alt="ARM Cortex-M" />
<img src="https://img.shields.io/badge/FreeRTOS-5BA300?style=flat" alt="FreeRTOS" />
<img src="https://img.shields.io/badge/Intel_FPGA-0071C5?style=flat&logo=intel&logoColor=white" alt="Intel FPGA" />
<img src="https://img.shields.io/badge/GNU_Radio-1E3A5F?style=flat" alt="GNU Radio" />
<br/><br/>
<b>Microcontrollers</b><br/>
<img src="https://img.shields.io/badge/STM32F4-03234B?style=flat&logo=stmicroelectronics&logoColor=white" alt="STM32F4" />
<img src="https://img.shields.io/badge/ESP32-E7352C?style=flat&logo=espressif&logoColor=white" alt="ESP32" />
<img src="https://img.shields.io/badge/ESP8266-E7352C?style=flat&logo=espressif&logoColor=white" alt="ESP8266" />
<img src="https://img.shields.io/badge/RP2040-A22846?style=flat&logo=raspberrypi&logoColor=white" alt="RP2040" />
<img src="https://img.shields.io/badge/MSP432-CC0000?style=flat" alt="MSP432" />
<img src="https://img.shields.io/badge/MSP430-CC0000?style=flat" alt="MSP430" />
<img src="https://img.shields.io/badge/TM4C-CC0000?style=flat" alt="TM4C" />
<br/><br/>
<b>Hardware & Tools</b><br/>
<img src="https://img.shields.io/badge/KiCad-314CB0?style=flat&logo=kicad&logoColor=white" alt="KiCad" />
<img src="https://img.shields.io/badge/EasyEDA-5588FF?style=flat&logo=easyeda&logoColor=white" alt="EasyEDA" />
<img src="https://img.shields.io/badge/Eagle-0696D7?style=flat&logo=autodesk&logoColor=white" alt="Eagle" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black" alt="Linux" />
<img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" alt="Git" />
<img src="https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat&logo=gitlab&logoColor=white" alt="GitLab CI" />
<br/><br/>

## GitHub

<div align="center">

<img width="49%" src="https://github-stats-extended.vercel.app/api?username=jminjares4&show_icons=true&include_all_commits=true&count_private=true&show=contributions,prs_merged&hide=contribs,issues&rank_icon=github&ring_color=2f81f7&number_format=long&custom_title=GitHub%20Stats&card_width=430&bg_color=00000000&hide_border=true&title_color=2f81f7&icon_color=2f81f7&text_color=7d8590" alt="GitHub stats" />
<img width="49%" src="https://github-stats-extended.vercel.app/api/top-langs/?username=jminjares4&layout=donut&langs_count=6&size_weight=0.5&count_weight=0.5&hide=html,css,javascript,makefile,cmake,tex,batchfile,xs&custom_title=Top%20Languages&card_width=430&bg_color=00000000&hide_border=true&title_color=2f81f7&icon_color=2f81f7&text_color=7d8590" alt="Top languages" />

</div>