<div class="post-body post-content">

<style> 
table tr td{
  border:1px solid #CCCCCC;border-width: 1px;padding:5px;
}
table input,table form,table textarea,table button {-webkit-appearance: auto;  -moz-appearance: auto; appearance: auto;}
</style>
<table class="contentpaneopen" style="width:100%;border-spacing: 0;">
<tbody>
<tr>
<td valign="top">

<table border="0" cellpadding="0" cellspacing="0" style="width: 100%;padding: 5px;">
<tbody>
<tr>
<td>
<form id="f">
<table border="0" style="width: 100%;font-size: 14px;">
<tr>
<td>Currency Pair</td>
<td><select class="f3" id="pair" name="pair" onchange="stop_pip_check()" style="width:100px;"><option value="EUR/USD">EUR/USD</option><option value="GBP/USD">GBP/USD</option><option value="USD/JPY">USD/JPY</option><option value="USD/CHF">USD/CHF</option><option value="USD/CAD">USD/CAD</option><option value="EUR/JPY">EUR/JPY</option><option value="GBP/JPY">GBP/JPY</option><option value="AUD/USD">AUD/USD</option><option value="NZD/USD">NZD/USD</option><option value="EUR/GBP">EUR/GBP</option><option value="EUR/CHF">EUR/CHF</option><option value="EUR/AUD">EUR/AUD</option><option value="EUR/CAD">EUR/CAD</option><option value="EUR/NZD">EUR/NZD</option><option value="GBP/CHF">GBP/CHF</option><option value="GBP/AUD">GBP/AUD</option><option value="GBP/CAD">GBP/CAD</option><option value="GBP/NZD">GBP/NZD</option><option value="AUD/CHF">AUD/CHF</option><option value="CAD/CHF">CAD/CHF</option><option value="CHF/JPY">CHF/JPY</option><option value="NZD/CHF">NZD/CHF</option><option value="AUD/CAD">AUD/CAD</option><option value="AUD/JPY">AUD/JPY</option><option value="AUD/NZD">AUD/NZD</option><option value="CAD/JPY">CAD/JPY</option><option value="NZD/CAD">NZD/CAD</option><option value="NZD/JPY">NZD/JPY</option><option value="USD/ZAR">USD/ZAR</option></select></td>
</tr>
<tr>
<td>Account Currency</td>
<td>
<select class="f3" id="currency" name="currency" style="width:100px;">
<option value="USD">USD</option>
<option value="EUR">EUR</option>
<option value="ZAR">ZAR</option>
<option value="GBP">GBP</option>
<option value="AED">AED</option>
<option value="NGN">NGN</option>
</select></td>
</tr>
<tr>
<td>Long/Short</td>
<td>
<input checked="" id="ls_long" name="ls_radio" onchange="stop_pip_check()" type="radio" value="1"/>Long
            <input id="ls_short" name="ls_radio" onchange="stop_pip_check()" type="radio" value="1"/>Short
        </td>
</tr>
</table>
<table border="0" style="width: 100%;font-size: 14px;">
<tr>
<td style="padding-right:10px;">Lot size</td>
<td style="padding-right:30px;"><input class="f2" id="lot_size" name="lots_size" onchange="control_check()" style="width:70px;" type="text"/></td>
<td style="padding-right:10px;"> </td>
<td> </td>
</tr>
<tr>
<td style="padding-right:10px;">Entry Price</td>
<td style="padding-right:30px;"><input class="f2" id="entry_price" name="entry_price" onchange="stop_pip_check()" style="width:70px;" type="text"/></td>
<td style="padding-right:10px;"> </td>
<td> </td>
</tr>
<tr>
<td style="padding-right:10px;">Stop Price</td>
<td style="padding-right:30px;"><input class="f2" id="stop_price" name="stop_price" onchange="stop_pip_check()" style="width:70px;" type="text"/></td>
<td style="padding-right:10px;">Control</td>
<td><div id="control" name="control"></div></td>
</tr>
<tr>
<td style="padding-right:10px;">Target 1 Price</td>
<td style="padding-right:30px;"><input class="f2" id="target_1" name="target_1" style="width:70px;" type="text"/></td>
<td style="padding-right:10px;">Lots Closed at T1</td>
<td><input class="f2" id="lots_1" name="lots_1" onchange="control_check()" style="width:70px;" type="text"/></td>
</tr>
<tr>
<td style="padding-right:10px;">Target 2 Price</td>
<td style="padding-right:30px;"><input class="f2" id="target_2" name="target_2" style="width:70px;" type="text"/></td>
<td style="padding-right:10px;">Lots Closed at T2</td>
<td><input class="f2" id="lots_2" name="lots_2" onchange="control_check()" style="width:70px;" type="text"/></td>
</tr>
<tr>
<td style="padding-right:10px;">Target 3 Price</td>
<td style="padding-right:30px;"><input class="f2" id="target_3" name="target_3" style="width:70px;" type="text"/></td>
<td style="padding-right:10px;">Lots Closed at T3</td>
<td><input class="f2" id="lots_3" name="lots_3" onchange="control_check()" style="width:70px;" type="text"/></td>
</tr>
<tr>
<td colspan="4">Stop size in Pips: <span id="stop_pip" name="stop_pip"></span></td>
</tr>
</table>
<br/>
<label id="error" style="border:2px solid red; display:none; font-size:12px;"></label>
<br/>
<center>
<input class="f3" onclick="CalcPV();" type="button" value="Calculate"/>
</center>
<br/><br/>
<table border="0" cellpadding="5" cellspacing="0" class="result" style="width: 100%;font-size: 14px;">
<tr>
<th> </th><th>Profit and Loss</th>
</tr>
<tr>
<td>Target 1</td><td><div id="res_pl_1" name="res_pl_1"></div></td>
</tr>
<tr>
<td>Target 2</td><td><div id="res_pl_2" name="res_pl_2"></div></td>
</tr>
<tr>
<td>Target 3</td><td><div id="res_pl_3" name="res_pl_3"></div></td>
</tr>
<tr>
<td>Total</td><td><div id="res_pl_sum" name="res_pl_sum"></div></td>
</tr>
<tr>
<td colspan="4">Return to Risk: <span id="ret_risk" name="ret_risk"></span></td>
</tr>
</table>
</form>

</td>
</tr>
</tbody>
</table>
</td>
</tr>
</tbody>
</table>



</div>