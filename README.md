# Arabic storefront checklist

What I check on an Arabic storefront before I say it is done. Twenty checks, in the order I run them, on a phone-width screen first.

I build and fix Arabic-first storefronts (Angular, NestJS, Salla). This list is what actually finds the problems, not what sounds thorough. Nothing here needs a paid tool.

Last checked: 18 December 2026.

---

## 1. The first screen

1. Open the store at 390px wide. Does the first screen show a product, its price, and a way to order?
2. Turn the wifi off and reload. Is the first screen still usable before images finish?
3. Is any offer banner covering the products it is meant to sell? (Full-screen promo panels on load are the most common version of this.)
4. Does the logo or slider push the products below the fold on a small phone?

## 2. Direction and layout

5. Search the stylesheet for `left`, `right`, `margin-left`, `padding-right`. Each one should be `inline-start` / `inline-end` unless it is deliberately physical.
6. Does the cart badge sit on the correct side of the cart icon?
7. Do breadcrumb separators and chevrons point the right way after the flip?
8. Do icons that must not mirror (logos, product photos, clocks) stay unmirrored?

## 3. Text that mixes Arabic and Latin

9. Put a Latin brand name, an Arabic product name, a price and a quantity in one card. Does it still read correctly?
10. Are prices using the digit style you chose on purpose, with the currency on the intended side?
11. Does a phone number or SKU inside an Arabic sentence reorder into nonsense?

## 4. Forms and checkout

12. Walk the entire purchase path in Arabic only, with the browser language set to Arabic. Any English validation message that leaks through is a bug.
13. Do error messages appear next to the field they belong to, on the correct side?
14. Is the required-field marker on the correct side of the label?
15. With the keyboard open at 390px, is the form still usable?
16. Does the order confirmation show the right total, currency and address format?

## 5. Type and loading

17. Is one Arabic-capable font family used everywhere, with no silent fallback to a system face on some elements?
18. Is Arabic body line-height around 1.7, or is it set like Latin and cramped?
19. Block the webfont and reload: does the layout jump when it swaps in?
20. Check the page at 320px wide. Long Arabic words and buttons are where overflow appears.

---

## How to use it

Run it on your own store before you spend on ads. Most of the failures above are invisible on a laptop and obvious on a phone, which is where the customers are.

If you want the longer version of why each check exists, I wrote it up: https://dev.to/ziadtaha/arabic-rtl-is-not-a-css-flag-five-things-that-break-in-a-real-storefront-4baa

## What this is not

- Not a scanner or a tool. It is a list a person runs by hand.
- Not a guarantee that a store passes accessibility or performance audits.
- Not a template of opinions about design. Every check is about whether a customer can see a price and order.

## Arabic

قائمة فحص سريعة لأي متجر عربي قبل ما تحكم إنه خلص:

1. افتح المتجر على عرض ٣٩٠ بكسل. أول شاشة فيها منتج وسعره وطريقة الطلب؟
2. اقفل الواي فاي واعمل تحديث. أول شاشة لسه قابلة للاستخدام قبل ما الصور تحمّل؟
3. في بانر عرض مغطي المنتجات اللي المفروض يبيعها؟
4. المسار كله بالعربي بس: أي رسالة خطأ إنجليزية بتبان للعميل؟
5. أسعار وأسماء لاتينية جوه جملة عربية: الترتيب لسه مفهوم؟
6. الأيقونات والأسهم بعد قلب الاتجاه: بتشاور صح؟
7. فونت عربي واحد في كل الصفحة، والارتفاع بين السطور مريح؟
8. جرّب ٣٢٠ بكسل: الكلمات الطويلة والأزرار بتفيض بره الشاشة؟

لو عايز النسخة الطويلة بكل سبب: https://dev.to/ziadtaha/arabic-rtl-is-not-a-css-flag-five-things-that-break-in-a-real-storefront-4baa
