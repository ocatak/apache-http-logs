
# The apache-http-logs Dataset Description
Our public dataset to detect vulnerability scans, XSS and SQLI attacks, examine access log files for detections for cyber security researchers.

**Cite The DataSet**  
If you find those results useful please cite them :
     
     @article{BASSEYYAR201828,
        title = "Detection of attack-targeted scans from the Apache HTTP Server access logs",
        journal = "Applied Computing and Informatics",
        volume = "14",
        number = "1",
        pages = "28 - 36",
        year = "2018",
        issn = "2210-8327",
        doi = "https://doi.org/10.1016/j.aci.2017.04.002",
        url = "http://www.sciencedirect.com/science/article/pii/S2210832717300169",
        author = "Merve Baş Seyyar and Ferhat Özgür Çatak and Ensar Gül",
        keywords = "Rule-based model, Log analysis, Scan detection, Web application security, XSS detection, SQLI detection",
    }

## Introduction
A web application is visited for different reasons: by regular users, by crawlers and bots that index it, and by attackers who scan it for weaknesses before an attack. An attack-targeted scan is an early phase of a potential attack, so detecting it in the server's access logs gives defenders an early warning.

This dataset contains Apache HTTP Server access logs recorded while three widely used web vulnerability scanners scanned a test web server on a private lab network in December 2016. It was used to develop and evaluate a rule-based method that separates attack-oriented scans from other visits and also detects SQL injection (SQLi) and cross-site scripting (XSS) attempts.

The objectives of the study were:
* to detect vulnerability scans,
* to detect XSS and SQLi attacks,
* to do both by examining web server access log files.

## Files

| File | Scanner | Log lines |
|---|---|---|
| `acunetix.txt` | Acunetix | 6,538 |
| `netsparker.txt` | Netsparker | 7,313 |
| `w3af.txt` | w3af | 3,995 |

Each line is one request in the Apache combined log format (client IP, timestamp, request line, status code, response size, referrer and user agent), enclosed in double quotes. All IP addresses belong to a private lab network.

![Screenshot](overall.png)

## License

This dataset is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it for any purpose, including commercially, provided you give appropriate credit by citing:

> M. Baş Seyyar, F. Ö. Çatak and E. Gül, "Detection of attack-targeted scans from the Apache HTTP Server access logs," *Applied Computing and Informatics*, vol. 14, no. 1, pp. 28–36, 2018. doi:[10.1016/j.aci.2017.04.002](https://doi.org/10.1016/j.aci.2017.04.002)

See [LICENSE](LICENSE) for the full license text.
