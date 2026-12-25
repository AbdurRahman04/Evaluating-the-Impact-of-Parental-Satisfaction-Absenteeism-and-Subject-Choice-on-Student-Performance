# Dataset and analysis notes

The project uses version 6 of the [Students’ Academic Performance Dataset](https://www.kaggle.com/datasets/aljarah/xAPI-Edu-Data), also known as xAPI-Edu-Data. Elaf Abu Amrieh, Thair Hamtini, and Ibrahim Aljarah collected the data using the Kalboard 360 learning platform. The source listing specifies the [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) license. The explorer’s group totals use the same license.

The notebook downloads the original CSV from the source. The dashboard embeds only grouped counts and sums by subject, recorded gender, parental satisfaction, and absenteeism.

| Column | How the project uses it |
| :--- | :--- |
| `raisedhands` | Recorded raised hands. This is the ANOVA response and the participation measure in the explorer. |
| `ParentschoolSatisfaction` | Parent school satisfaction, recorded as Good or Bad. |
| `StudentAbsenceDays` | Recorded absence category, Under-7 or Above-7. The data contain categories for absences. |
| `Topic` | The recorded subject, with 12 categories in the data. |
| `gender` | The recorded F or M category. The additive model includes it as a block. |
| `Class` | The dataset’s separate ordinal academic grade bands. L, M, and H are shown as Low, Middle, and High. |

## Analysis checks

The dataset has 480 records, including 289 in the Under-7 group and 191 in the Above-7 group. The notebook matches the [report](../Project%20experiment%20report.pdf) F statistics with the additive model below.

```text
raisedhands ~ ParentschoolSatisfaction + StudentAbsenceDays + Topic + gender
```

The sums of squares are sequential and depend on the displayed term order. Grade band distributions are descriptive group counts. The interactive page leaves means and grade distributions blank for any displayed group with fewer than five records. Because the dataset is observational, the model summarizes associations.
