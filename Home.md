using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using FL.Class;

namespace FL.Helper
{
    public static class PGHelper
    {
        /// <summary>
        /// 取得是否為動爻及化卦爻數
        /// </summary>
        /// <param name="model"></param>
        public static void GetIsAction(ref EightTextClass model)
        {
            string isActionStr = string.Empty;
            string detailPGKeyStr = string.Empty;

            model.LabelMainPGKey += model.hfYu6;
            model.LabelMainPGKey += model.hfYu5;
            model.LabelMainPGKey += model.hfYu4;
            model.LabelMainPGKey += model.hfYu3;
            model.LabelMainPGKey += model.hfYu2;
            model.LabelMainPGKey += model.hfYu1;
            

            if (model.LabelMainPGKey.Contains("2") || model.LabelMainPGKey.Contains("4"))
                model.IsAction = "1";

            detailPGKeyStr = GetNotAction(model.hfYu6, ref isActionStr);
            model.LabelDetailPGKey += detailPGKeyStr;

            detailPGKeyStr = GetNotAction(model.hfYu5, ref isActionStr);
            model.LabelDetailPGKey += detailPGKeyStr;

            detailPGKeyStr = GetNotAction(model.hfYu4, ref isActionStr);
            model.LabelDetailPGKey += detailPGKeyStr;

            detailPGKeyStr = GetNotAction(model.hfYu3, ref isActionStr);
            model.LabelDetailPGKey += detailPGKeyStr;

            detailPGKeyStr = GetNotAction(model.hfYu2, ref isActionStr);
            model.LabelDetailPGKey += detailPGKeyStr;

            detailPGKeyStr = GetNotAction(model.hfYu1, ref isActionStr);
            model.LabelDetailPGKey += detailPGKeyStr;
        }

        /// <summary>
        /// 取得化卦爻數
        /// </summary>
        /// <param name="hfYuStr"></param>
        /// <param name="IsAction"></param>
        /// <returns></returns>
        public static string GetNotAction(string hfYuStr, ref string IsAction)
        {
            string result = string.Empty;
            IsAction = "0";

            if (hfYuStr == "2")
            {
                result = "3";
                IsAction = "1";
            }
            else if (hfYuStr == "4")
            {
                result = "1";
                IsAction = "1";
            }
            else
            {
                result = hfYuStr;
            }

            return result;
        }

        /// <summary>
        /// 取得64卦爻數
        /// </summary>
        /// <param name="strKey"></param>
        /// <returns></returns>
        public static string GetPG(string strKey, ref string PGPlate)
        {
            string result = string.Empty;
            strKey = strKey.Replace('2', '1').Replace('4', '3');

            #region 乾宮

            if (strKey == "111111")
                result = "乾為天";
            else if (strKey == "111113")
                result = "天風姤";
            else if (strKey == "111133")
                result = "天山遯";
            else if (strKey == "111333")
                result = "天地否";
            else if (strKey == "113333")
                result = "風地觀";
            else if (strKey == "133333")
                result = "山地剝";
            else if (strKey == "131333")
                result = "火地晉";
            else if (strKey == "131111")
                result = "火天大有";

            if (!string.IsNullOrEmpty(result))
            {
                PGPlate = "乾";
                return result;
            }

            #endregion

            #region 兌宮

            if (strKey == "311311")
                result = "兌為澤";
            else if (strKey == "311313")
                result = "澤水困";
            else if (strKey == "311333")
                result = "澤地萃";
            else if (strKey == "311133")
                result = "澤山小過";
            else if (strKey == "313133")
                result = "水山蹇";
            else if (strKey == "333133")
                result = "地山謙";
            else if (strKey == "331133")
                result = "雷山小過";
            else if (strKey == "331311")
                result = "雷澤歸妹";

            if (!string.IsNullOrEmpty(result))
            {
                PGPlate = "兌";
                return result;
            }

            #endregion

            #region 離宮

            if (strKey == "131131")
                result = "離為火";
            else if (strKey == "131133")
                result = "火山旅";
            else if (strKey == "131113")
                result = "火風鼎";
            else if (strKey == "131313")
                result = "火水未濟";
            else if (strKey == "133313")
                result = "山水蒙";
            else if (strKey == "113313")
                result = "風水渙";
            else if (strKey == "111313")
                result = "天水訟";
            else if (strKey == "111131")
                result = "天火同人";

            if (!string.IsNullOrEmpty(result))
            {
                PGPlate = "離";
                return result;
            }

            #endregion

            #region 震宮

            if (strKey == "331331")
                result = "震為雷";
            else if (strKey == "331333")
                result = "雷地豫";
            else if (strKey == "331313")
                result = "雷水解";
            else if (strKey == "331113")
                result = "雷風恆";
            else if (strKey == "333113")
                result = "地風升";
            else if (strKey == "313113")
                result = "水風井";
            else if (strKey == "311113")
                result = "澤風大過";
            else if (strKey == "311331")
                result = "澤雷隨";

            if (!string.IsNullOrEmpty(result))
            {
                PGPlate = "震";
                return result;
            }

            #endregion

            #region 巽宮

            if (strKey == "113113")
                result = "巽為風";
            else if (strKey == "113111")
                result = "風天小畜";
            else if (strKey == "113131")
                result = "風火家人";
            else if (strKey == "113331")
                result = "風雷益";
            else if (strKey == "111331")
                result = "天雷無妄";
            else if (strKey == "131331")
                result = "火雷噬嗑";
            else if (strKey == "133331")
                result = "山雷頤";
            else if (strKey == "133113")
                result = "山風蠱";

            if (!string.IsNullOrEmpty(result))
            {
                PGPlate = "巽";
                return result;
            }

            #endregion

            #region 坎宮

            if (strKey == "313313")
                result = "坎為水";
            else if (strKey == "313311")
                result = "水澤節";
            else if (strKey == "313331")
                result = "水雷屯";
            else if (strKey == "313131")
                result = "水火未濟";
            else if (strKey == "311131")
                result = "澤火革";
            else if (strKey == "331131")
                result = "雷火豐";
            else if (strKey == "333131")
                result = "地火明夷";
            else if (strKey == "333313")
                result = "地水師";

            if (!string.IsNullOrEmpty(result))
            {
                PGPlate = "坎";
                return result;
            }

            #endregion

            #region 艮宮

            if (strKey == "133133")
                result = "艮為山";
            else if (strKey == "133131")
                result = "山火賁";
            else if (strKey == "133111")
                result = "山天大畜";
            else if (strKey == "133311")
                result = "山澤損";
            else if (strKey == "131311")
                result = "火澤睽";
            else if (strKey == "111311")
                result = "天澤履";
            else if (strKey == "113311")
                result = "風澤中孚";
            else if (strKey == "113133")
                result = "風山漸";

            if (!string.IsNullOrEmpty(result))
            {
                PGPlate = "艮";
                return result;
            }

            #endregion

            #region 坤宮

            if (strKey == "333333")
                result = "坤為地";
            else if (strKey == "333331")
                result = "地雷復";
            else if (strKey == "333311")
                result = "地澤臨";
            else if (strKey == "333111")
                result = "地天泰";
            else if (strKey == "331111")
                result = "雷天大壯";
            else if (strKey == "311111")
                result = "澤天夬";
            else if (strKey == "313111")
                result = "水天需";
            else if (strKey == "313333")
                result = "水地比";

            if (!string.IsNullOrEmpty(result))
            {
                PGPlate = "坤";
                return result;
            }

            #endregion

            return result;
        }

        /// <summary>
        /// 取得卦的納甲
        /// </summary>
        /// <param name="strKey"></param>
        /// <returns></returns>
        public static string GetPGNG(string strKey)
        {
            string result = string.Empty;

            if (!string.IsNullOrEmpty(strKey))
            {
                strKey = strKey.Replace('2', '1').Replace('4', '3');

                #region 上卦
                string topPGStr = strKey.Substring(0, 3);
                switch (topPGStr)
                {
                    case "111":
                        result += "戌申午";
                        break;
                    case "311":
                        result += "未酉亥";
                        break;
                    case "131":
                        result += "巳未酉";
                        break;
                    case "331":
                        result += "戌申午";
                        break;
                    case "113":
                        result += "卯巳未";
                        break;
                    case "313":
                        result += "子戌申";
                        break;
                    case "133":
                        result += "寅子戌";
                        break;
                    case "333":
                        result += "酉亥丑";
                        break;
                }
                #endregion

                #region 下卦
                string bottomPGStr = strKey.Substring(3, 3); 
                switch (bottomPGStr)
                {
                    case "111":
                        result += "辰寅子";
                        break;
                    case "311":
                        result += "丑卯巳";
                        break;
                    case "131":
                        result += "亥丑卯";
                        break;
                    case "331":
                        result += "辰寅子";
                        break;
                    case "113":
                        result += "酉亥丑";
                        break;
                    case "313":
                        result += "午辰寅";
                        break;
                    case "133":
                        result += "申午辰";
                        break;
                    case "333":
                        result += "卯巳未";
                        break;
                }
                #endregion
            }

            return result;
        }

        /// <summary>
        /// 取得卦的六親
        /// </summary>
        /// <param name="model"></param>
        public static void GetLiuQin(ref EightTextClass model)
        {
            #region 本卦
            model.LabelMainLiuQin1 = GetLiuQinStr(model.PGPlate, model.LabelMainNG1);
            model.LabelMainLiuQin2 = GetLiuQinStr(model.PGPlate, model.LabelMainNG2);
            model.LabelMainLiuQin3 = GetLiuQinStr(model.PGPlate, model.LabelMainNG3);
            model.LabelMainLiuQin4 = GetLiuQinStr(model.PGPlate, model.LabelMainNG4);
            model.LabelMainLiuQin5 = GetLiuQinStr(model.PGPlate, model.LabelMainNG5);
            model.LabelMainLiuQin6 = GetLiuQinStr(model.PGPlate, model.LabelMainNG6);
            #endregion

            #region 化卦
            model.LabelDetailLiuQin1 = model.LabelDetailLiuQin2 = model.LabelDetailLiuQin3 = model.LabelDetailLiuQin4 =
                model.LabelDetailLiuQin5 = model.LabelDetailLiuQin6 = string.Empty;

            if (model.hfYu1 == "2" || model.hfYu1 == "4")
                model.LabelDetailLiuQin1 = GetLiuQinStr(model.PGPlate, model.LabelDetailNG1);

            if (model.hfYu2 == "2" || model.hfYu2 == "4")
                model.LabelDetailLiuQin2 = GetLiuQinStr(model.PGPlate, model.LabelDetailNG2);

            if (model.hfYu3 == "2" || model.hfYu3 == "4")
                model.LabelDetailLiuQin3 = GetLiuQinStr(model.PGPlate, model.LabelDetailNG3);

            if (model.hfYu4 == "2" || model.hfYu4 == "4")
                model.LabelDetailLiuQin4 = GetLiuQinStr(model.PGPlate, model.LabelDetailNG4);

            if (model.hfYu5 == "2" || model.hfYu5 == "4")
                model.LabelDetailLiuQin5 = GetLiuQinStr(model.PGPlate, model.LabelDetailNG5);

            if (model.hfYu6 == "2" || model.hfYu6 == "4")
                model.LabelDetailLiuQin6 = GetLiuQinStr(model.PGPlate, model.LabelDetailNG6);
            #endregion
        }

        /// <summary>
        /// 取得卦的六親文字
        /// </summary>
        /// <param name="pgPlateStr">宮位</param>
        /// <param name="ngStr">納甲</param>
        /// <returns></returns>
        public static string GetLiuQinStr(string pgPlateStr, string ngStr)
        {
            string result = string.Empty;

            if (pgPlateStr == "乾" || pgPlateStr == "兌")
            {
                #region 乾&兌
                if (ngStr == "子" || ngStr == "亥")
                    result = "孫";
                else if (ngStr == "辰" || ngStr == "戌" || ngStr == "丑" || ngStr == "未")
                    result = "父";
                else if (ngStr == "寅" || ngStr == "卯")
                    result = "財";
                else if (ngStr == "巳" || ngStr == "午")
                    result = "官";
                else if (ngStr == "申" || ngStr == "酉")
                    result = "兄";

                return result;
                #endregion
            }
            else if (pgPlateStr == "艮" || pgPlateStr == "坤")
            {
                #region 艮&坤
                if (ngStr == "子" || ngStr == "亥")
                    result = "財";
                else if (ngStr == "辰" || ngStr == "戌" || ngStr == "丑" || ngStr == "未")
                    result = "兄";
                else if (ngStr == "寅" || ngStr == "卯")
                    result = "官";
                else if (ngStr == "巳" || ngStr == "午")
                    result = "父";
                else if (ngStr == "申" || ngStr == "酉")
                    result = "孫";

                return result;
                #endregion
            }
            else if (pgPlateStr == "震" || pgPlateStr == "巽")
            {
                #region 震&巽
                if (ngStr == "子" || ngStr == "亥")
                    result = "父";
                else if (ngStr == "辰" || ngStr == "戌" || ngStr == "丑" || ngStr == "未")
                    result = "財";
                else if (ngStr == "寅" || ngStr == "卯")
                    result = "兄";
                else if (ngStr == "巳" || ngStr == "午")
                    result = "孫";
                else if (ngStr == "申" || ngStr == "酉")
                    result = "官";

                return result;
                #endregion
            }
            else if (pgPlateStr == "離")
            {
                #region 離
                if (ngStr == "子" || ngStr == "亥")
                    result = "官";
                else if (ngStr == "辰" || ngStr == "戌" || ngStr == "丑" || ngStr == "未")
                    result = "孫";
                else if (ngStr == "寅" || ngStr == "卯")
                    result = "父";
                else if (ngStr == "巳" || ngStr == "午")
                    result = "兄";
                else if (ngStr == "申" || ngStr == "酉")
                    result = "財";

                return result;
                #endregion
            }
            else if (pgPlateStr == "坎")
            {
                #region 坎
                if (ngStr == "子" || ngStr == "亥")
                    result = "兄";
                else if (ngStr == "辰" || ngStr == "戌" || ngStr == "丑" || ngStr == "未")
                    result = "官";
                else if (ngStr == "寅" || ngStr == "卯")
                    result = "孫";
                else if (ngStr == "巳" || ngStr == "午")
                    result = "財";
                else if (ngStr == "申" || ngStr == "酉")
                    result = "父";

                return result;
                #endregion
            }

            return result;
        }

        /// <summary>
        /// 取得旺相
        /// </summary>
        /// <param name="str">月支</param>
        /// <returns></returns>
        public static string GetWangXiang(string str)
        {
            string result = string.Empty;

            if (str == "子" || str == "亥")
                result = "水<br/>木";
            else if (str == "辰" || str == "戌" || str == "丑" || str == "未")
                result = "土<br/>金";
            else if (str == "寅" || str == "卯")
                result = "木<br/>火";
            else if (str == "午" || str == "巳")
                result = "火<br/>土";
            else if (str == "申" || str == "酉")
                result = "金<br/>水";

            return result;
        }

        /// <summary>
        /// 取得月破日沖
        /// </summary>
        /// <param name="str">月支/日支</param>
        /// <returns></returns>
        public static string GetChong(string str)
        {
            string result = string.Empty;

            switch(str)
            {
                case "子":
                    result = "午";
                    break;
                case "丑":
                    result = "未";
                    break;
                case "寅":
                    result = "申";
                    break;
                case "卯":
                    result = "酉";
                    break;
                case "辰":
                    result = "戌";
                    break;
                case "巳":
                    result = "亥";
                    break;
                case "午":
                    result = "子";
                    break;
                case "未":
                    result = "丑";
                    break;
                case "申":
                    result = "寅";
                    break;
                case "酉":
                    result = "卯";
                    break;
                case "戌":
                    result = "辰";
                    break;
                case "亥":
                    result = "巳";
                    break;
            }

            return result;
        }

        /// <summary>
        /// 取得空亡
        /// </summary>
        /// <param name="model"></param>
        public static void GetKongWang(ref EightTextClass model)
        {
            int iT = EightTextHelper.GetTNum(model.LabelE5);
            int iD = EightTextHelper.GetDNum(model.LabelE6);
            int iKongWang1 = 0, iKongWang2 = 0;

            for (int i = 1; i <= 12; i++)
            {
                if (iD > 12)
                    iD = 1;

                if (iT == 10)
                {
                    iKongWang1 = iD + 1;
                    iKongWang2 = iD + 2;
                    break;
                }

                iT++;
                iD++;
            }

            model.PGKongWang = EightTextHelper.GetD(iKongWang1.ToString()) + "<br/>" + EightTextHelper.GetD(iKongWang2.ToString());
        }
    }
}
