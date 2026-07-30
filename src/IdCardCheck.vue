<template>
  <ToolLayout icon="🪪" title="身份证校验工具" description="校验身份证号合法性，提取地区/生日/性别信息">
    <div class="tool-page">
      <div class="flex gap-2 mb-3">
        <input type="text" v-model="idCard" class="flex-1 px-3 py-2 text-lg rounded-lg border border-[var(--color-border)] bg-[var(--color-bg)] text-[var(--color-text)] font-mono" placeholder="输入18位身份证号" maxlength="18" @input="check" />
        <button class="btn btn-secondary" @click="clear">清空</button>
      </div>

      <div v-if="result" class="p-4 bg-[var(--color-bg)] rounded-lg" :class="result.valid ? 'border-2 border-green-500' : 'border-2 border-red-500'">
        <div class="text-center mb-4">
          <div class="text-3xl font-bold" :class="result.valid ? 'text-green-500' : 'text-red-500'">
            {{ result.valid ? '✅ 身份证号有效' : '❌ 身份证号无效' }}
          </div>
          <div v-if="!result.valid" class="text-sm text-red-400 mt-1">{{ result.error }}</div>
        </div>

        <div v-if="result.valid" class="grid grid-cols-2 md:grid-cols-3 gap-3">
          <div class="p-3 rounded border border-[var(--color-border)]">
            <div class="text-xs text-[var(--color-text-secondary)]">地区</div>
            <div class="font-bold">{{ result.province }}</div>
          </div>
          <div class="p-3 rounded border border-[var(--color-border)]">
            <div class="text-xs text-[var(--color-text-secondary)]">城市代码</div>
            <div class="font-bold">{{ result.city }}</div>
          </div>
          <div class="p-3 rounded border border-[var(--color-border)]">
            <div class="text-xs text-[var(--color-text-secondary)]">区县代码</div>
            <div class="font-bold">{{ result.district }}</div>
          </div>
          <div class="p-3 rounded border border-[var(--color-border)]">
            <div class="text-xs text-[var(--color-text-secondary)]">出生日期</div>
            <div class="font-bold">{{ result.birthday }}</div>
          </div>
          <div class="p-3 rounded border border-[var(--color-border)]">
            <div class="text-xs text-[var(--color-text-secondary)]">性别</div>
            <div class="font-bold">{{ result.gender }}</div>
          </div>
          <div class="p-3 rounded border border-[var(--color-border)]">
            <div class="text-xs text-[var(--color-text-secondary)]">年龄</div>
            <div class="font-bold">{{ result.age }} 岁</div>
          </div>
          <div class="p-3 rounded border border-[var(--color-border)]">
            <div class="text-xs text-[var(--color-text-secondary)]">生肖</div>
            <div class="font-bold">{{ result.zodiac }}</div>
          </div>
          <div class="p-3 rounded border border-[var(--color-border)]">
            <div class="text-xs text-[var(--color-text-secondary)]">星座</div>
            <div class="font-bold">{{ result.constellation }}</div>
          </div>
        </div>

        <p class="text-xs text-[var(--color-text-secondary)] mt-4">
          ⚠️ 本工具仅做格式校验和信息提取，不会存储或上传任何数据
        </p>
      </div>
    </div>
  </ToolLayout>
</template>

<script setup>
import ToolLayout from "../components/ToolLayout.vue";
import { ref } from "vue";

const idCard = ref("");
const result = ref(null);

const provinces = {
  "11":"北京","12":"天津","13":"河北","14":"山西","15":"内蒙古",
  "21":"辽宁","22":"吉林","23":"黑龙江",
  "31":"上海","32":"江苏","33":"浙江","34":"安徽","35":"福建","36":"江西","37":"山东",
  "41":"河南","42":"湖北","43":"湖南","44":"广东","45":"广西","46":"海南",
  "50":"重庆","51":"四川","52":"贵州","53":"云南","54":"西藏",
  "61":"陕西","62":"甘肃","63":"青海","64":"宁夏","65":"新疆",
  "71":"台湾","81":"香港","82":"澳门"
};

const zodiacs = ["🐭 鼠","🐮 牛","🐯 虎","🐰 兔","🐲 龙","🐍 蛇","🐴 马","🐑 羊","🐵 猴","🐔 鸡","🐶 狗","🐷 猪"];
const constellations = [
  { name: "摩羯座", end: [1,19] }, { name: "水瓶座", end: [2,18] }, { name: "双鱼座", end: [3,20] },
  { name: "白羊座", end: [4,19] }, { name: "金牛座", end: [5,20] }, { name: "双子座", end: [6,21] },
  { name: "巨蟹座", end: [7,22] }, { name: "狮子座", end: [8,22] }, { name: "处女座", end: [9,22] },
  { name: "天秤座", end: [10,23] }, { name: "天蝎座", end: [11,22] }, { name: "射手座", end: [12,21] },
  { name: "摩羯座", end: [12,31] }
];

function getConstellation(m, d) {
  for (const c of constellations) {
    if (m < c.end[0] || (m === c.end[0] && d <= c.end[1])) return c.name;
  }
  return "摩羯座";
}

// 加权因子
const weights = [7,9,10,5,8,4,2,1,6,3,7,9,10,5,8,4,2];
const checkCodes = ['1','0','X','9','8','7','6','5','4','3','2'];

function isValidDate(y, m, d) {
  if (m < 1 || m > 12 || d < 1 || d > 31) return false;
  const date = new Date(y, m - 1, d);
  return date.getFullYear() === y && date.getMonth() === m - 1 && date.getDate() === d;
}

function check() {
  const card = idCard.value.trim().toUpperCase();
  if (card.length === 0) { result.value = null; return; }
  
  if (card.length !== 18) {
    result.value = { valid: false, error: "身份证号必须为18位" };
    return;
  }
  
  if (!/^\d{17}[\dX]$/.test(card)) {
    result.value = { valid: false, error: "格式错误：前17位必须为数字，最后一位为数字或X" };
    return;
  }
  
  // 校验码
  let sum = 0;
  for (let i = 0; i < 17; i++) {
    sum += parseInt(card[i]) * weights[i];
  }
  const expected = checkCodes[sum % 11];
  if (card[17] !== expected) {
    result.value = { valid: false, error: `校验码错误：应为 ${expected}，实际为 ${card[17]}` };
    return;
  }
  
  // 提取信息
  const year = parseInt(card.substring(6, 10));
  const month = parseInt(card.substring(10, 12));
  const day = parseInt(card.substring(12, 14));
  
  if (!isValidDate(year, month, day)) {
    result.value = { valid: false, error: `出生日期无效：${year}年${month}月${day}日` };
    return;
  }
  
  const now = new Date();
  let age = now.getFullYear() - year;
  const bdayThisYear = new Date(now.getFullYear(), month - 1, day);
  if (bdayThisYear > now) age--;
  
  const gender = parseInt(card[16]) % 2 === 1 ? "👨 男" : "👩 女";
  const province = provinces[card.substring(0, 2)] || "未知";
  const zIdx = (year - 4) % 12;
  const constellation = getConstellation(month, day);
  
  result.value = {
    valid: true,
    province,
    city: card.substring(0, 4),
    district: card.substring(0, 6),
    birthday: `${year}年${month}月${day}日`,
    gender,
    age,
    zodiac: zodiacs[zIdx],
    constellation
  };
}

function clear() { idCard.value = ""; result.value = null; }
</script>
