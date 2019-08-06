# Platform Support

Below are tables for each of the **b-ber** formats that list the supported versions of various popular platforms and devices. 

**Legend**
- ✅ Full Support
- ⚠️ Partial Support (See Notes)
- 🚫 Not Supported


## Targets

### Epub
|Platform|Versions|Support|Notes|
|---|---|---|---|
|Books macOS|1.10|✅||
|Books iOS|4.2.3|✅||
|Marvin iOS|2.9.1|✅||
|Marvin Android|??|??||

### Mobi

|Platform|Versions|Support|Notes|
|---|---|---|---|
|Kindle App macOS|1.26.1|️⚠️|JavaScript is not supported|
|Kindle iOS|6.21|⚠️|JavaScript is not supported|
|Kindle Android|??|??|JavaScript is not supported|
|Amazon Kindle|2018|??|JavaScript is not supported|
|Amazon Kindle|2019|??|JavaScript is not supported|

**Note**  
For browser-based builds, we're already pinning the generated CSS with autoprefixer to the "last 2 versions" of any given browser and "> 2%" of global usage. This actually seems sort of broad, since "last 2 versions" will include stuff like Baidu Browser 7.12, which accounts for 0% of global usage, so this should be fined tuned, maybe to just "> 1%" of global usage, which yields the following: https://browserl.ist/?q=%3E1%25

### Web
#### Mobile 

|Platform|Versions|Support|Notes|
|---|---|---|---|
|Chrome for Android|75|✅||
|UC Browser for Android|12.12|✅||
|iOS Safari|12.0-12.3|✅||
|Opera Mini|all|✅||
|Samsung Internet|9.2|✅||

#### Desktop

|Platform|Versions|Support|Notes|
|---|---|---|---|
|Chrome|74-75|✅||
|Edge|17|??||
|Firefox|67|✅||
|IE|11|??||
|Safari|12.1|✅||

### Reader

|Platform|Versions|Support|Notes|
|---|---|---|---|
|Chrome|74-75|✅||
|Edge|17|??||
|Firefox|67|⚠️|Page breaks are unsupported|
|IE|11|??||
|Safari|12.1|✅||


### PDF

|Platform|Versions|Support|Notes|
|---|---|---|---|
|Preview macOS|9.0|✅||
|Adobe Acrobat macOS|2019.012.20034|✅||
