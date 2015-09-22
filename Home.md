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
                        result += "子寅辰";
                        break;
                    case "311":
                        result += "巳卯丑";
                        break;
                    case "131":
                        result += "卯丑亥";
                        break;
                    case "331":
                        result += "子寅辰";
                        break;
                    case "113":
                        result += "丑亥酉";
                        break;
                    case "313":
                        result += "寅辰午";
                        break;
                    case "133":
                        result += "辰午申";
                        break;
                    case "333":
                        result += "未巳卯";
                        break;
                }
                #endregion

                #region 下卦
                string bottomPGStr = strKey.Substring(3, 3);
                switch (bottomPGStr)
                {
                    case "111":
                        result += "午申戌";
                        break;
                    case "311":
                        result += "亥酉未";
                        break;
                    case "131":
                        result += "酉未巳";
                        break;
                    case "331":
                        result += "午申戌";
                        break;
                    case "113":
                        result += "未巳卯";
                        break;
                    case "313":
                        result += "申戌子";
                        break;
                    case "133":
                        result += "戌子寅";
                        break;
                    case "333":
                        result += "丑亥酉";
                        break;
                }
                #endregion
            }

            return result;
        }
    }
}
