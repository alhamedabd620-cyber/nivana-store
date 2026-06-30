const axios = require('axios');

const nivanaProducts = {
    "صابون_فحم": 80,
    "صابون_شوفان": 85,
    "صابون_جرجير": 90,
    "صابون_سدر": 95,
    "تنت": 120,
    "ليب_جلوس": 110,
    "شامبو_طبيعي": 180,
    "مخمرية": 150,
    "كريم_ترطيب": 140,
    "سيروم_بشرة": 250
};

const teamMembers = {
    "NADA10": "ندى أحمد",
    "AMAL20": "أمل محمد",
    "REEM30": "ريم علي"
};

const shippingRates = { "Cairo": 50, "Alexandria": 60, "Giza": 50 };

const customerCartOrder = {
    customerName: "ياسمين ممدوح",
    customerPhone: "01112345678",
    city: "Alexandria",
    addressDetails: "محطة الرمل",
    referralCode: "NADA10",
    items: [
        { id: "صابون_فحم", quantity: 2 },
        { id: "تنت", quantity: 1 }
    ]
};

async function checkoutNivanaOrder(cartOrder) {
    let productsTotal = 0;
    let itemsDescription = [];

    cartOrder.items.forEach(item => {
        const price = nivanaProducts[item.id] || 0;
        productsTotal += price * item.quantity;
        itemsDescription.push(`${item.id} (عدد:${item.quantity})`);
    });

    let memberName = "طلب مباشر (بدون كود)";
    if (cartOrder.referralCode && teamMembers[cartOrder.referralCode]) {
        memberName = teamMembers[cartOrder.referralCode];
    }

    const shippingFee = shippingRates[cartOrder.city] || 70;
    const finalCOD = productsTotal + shippingFee;

    const shippingPayload = {
        type: 10,
        cod: finalCOD, 
        dropOffAddress: {
            city: "EG-02",
            firstLine: `${cartOrder.city} - ${cartOrder.addressDetails}`,
        },
        receiver: { firstName: cartOrder.customerName, phone: cartOrder.customerPhone },
        notes: `المنتجات: [${itemsDescription.join(', ')}] | تابع لعضو الفريق: (${memberName})`
    };

    try {
        const response = await axios.post('https://bosta.co', shippingPayload, {
            headers: { 'Authorization': 'YOUR_API_KEY_HERE', 'Content-Type': 'application/json' }
        });
        console.log("✅ تم إرسال الشحنة بنجاح! رقم التتبع:", response.data.trackingNumber);
    } catch (error) {
        console.log("\n📊 --- فاتورة براند نيفانا ---");
        console.log(`👤 العميل: ${cartOrder.customerName}`);
        console.log(`📦 المنتجات: ${itemsDescription.join(' + ')}`);
        console.log(`💵 المنتجات: ${productsTotal} ج.م | الشحن: ${shippingFee} ج.م`);
        console.log(`💰 الإجمالي المطلوب: ${finalCOD} ج.م`);
        console.log(`🎖️ العضو: [ ${memberName} ]`);
    }
}

checkoutNivanaOrder(customerCartOrder);
