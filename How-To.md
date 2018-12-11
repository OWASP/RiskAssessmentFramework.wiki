**Identifying a Risk**
The first step is to identify a security risk that needs to be rated. The tester needs to gather information about the threat agent involved, the attack that will be used, the vulnerability involved, and the impact of a successful exploit on the business<br>
Tools : [OWASP ZAP](https://github.com/zaproxy/zaproxy/wiki/Downloads) ,
[Burpsuite](https://portswigger.net/burp/communitydownload) ,
 [OWASP Dependency Check](https://www.owasp.org/index.php/OWASP_Dependency_Check)-> OWASP Top 10 2017 A9:2017-Using Components with Known Vulnerabilities ,
[OWASP Nettacker](https://github.com/zdresearch/OWASP-Nettacker)



**Likelihood factors**

<table style="height: 247px;" width="612">
<tbody>
<tr>
<td style="width: 54.1667px;" rowspan="2">Top 10 OWASP 2017</td>
<td style="width: 237.783px;" colspan="4"><strong><em>Threat Agent Factor</em></strong></td>
<td style="width: 281.95px;" colspan="4"><strong><em>&nbsp;Vulnerability factors</em></strong></td>
<td style="width: 10.1px;" rowspan="2"><strong>Score</strong></td>
</tr>
<tr>
<td style="width: 38.6667px;">Skill level</td>
<td style="width: 51.7167px;">Motive</td>
<td style="width: 94px;">Opportunity</td>
<td style="width: 35.4px;">Size</td>
<td style="width: 74px;">Ease of discovery</td>
<td style="width: 61.2px;"><strong><span style="color: #333333; font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: #ffffff; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;">Ease of Exploit</span></strong></td>
<td style="width: 68.75px;"><span style="color: #333333; font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: #ffffff; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;">Awareness</span></td>
<td style="width: 60px;"><span style="color: #333333; font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: #ffffff; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;">Intrusion Detection</span></td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>Injection </em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>Broken authentication</em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>Sensitive data exposure</em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>XML external entities (XXE)</em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>Broken access control</em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>Security misconfiguration</em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>Cross-site scripting (XSS)</em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>Insecure deserialization</em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>Using components with known vulnerabilities</em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>Insufficient logging and monitoring</em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>

**Impact factors**

<table style="height: 247px;" width="612">
<tbody>
<tr>
<td style="width: 54.1667px;" rowspan="2">Top 10 OWASP 2017</td>
<td style="width: 237.783px;" colspan="4"><strong><em>Technical Impact</em></strong></td>
<td style="width: 281.95px;" colspan="4"><strong><em>&nbsp; Business Impact</em></strong></td>
<td style="width: 10.1px;" rowspan="2"><strong>Score</strong></td>
</tr>
<tr>
<td style="width: 38.6667px;"><em>Loss of confidentiality</em></td>
<td style="width: 51.7167px;"><em>Loss of integrity</em></td>
<td style="width: 94px;"><em>Loss of availability</em></td>
<td style="width: 35.4px;"><em>Loss of accountability</em></td>
<td style="width: 74px;"><em>Financial damage</em></td>
<td style="width: 61.2px;"><em>Reputation damage</em></td>
<td style="width: 68.75px;"><em>Non-compliance</em></td>
<td style="width: 60px;"><em>Privacy violation</em></td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>Injection </em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>Broken authentication</em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>Sensitive data exposure</em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>XML external entities (XXE)</em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>Broken access control</em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>Security misconfiguration</em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>Cross-site scripting (XSS)</em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>Insecure deserialization</em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>Using components with known vulnerabilities</em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 54.1667px;"><em>Insufficient logging and monitoring</em></td>
<td style="width: 38.6667px;">&nbsp;</td>
<td style="width: 51.7167px;">&nbsp;</td>
<td style="width: 94px;">&nbsp;</td>
<td style="width: 35.4px;">&nbsp;</td>
<td style="width: 74px;">&nbsp;</td>
<td style="width: 61.2px;">&nbsp;</td>
<td style="width: 68.75px;">&nbsp;</td>
<td style="width: 60px;">&nbsp;</td>
<td style="width: 10.1px;">&nbsp;</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>

Overall Risk Severity = Likelihood x Impact

https://github.com/OWASP/RiskAssessmentFramework/blob/master/xls/OWASP%20Risk%20Rating%20Beta%201.xlsx