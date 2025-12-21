import asyncio
import random
from aiogram import Bot, Dispatcher, types
from aiogram.filters import Command

TELEGRAM_TOKEN = "8405533945:AAEcQyA6KBZYG4mvtZrgD41uBwpJxLLaCkY"

bot = Bot(token=TELEGRAM_TOKEN)
dp = Dispatcher()

games = {}

@dp.message(Command("start"))
async def start_cmd(message: types.Message):
    await message.answer(
        "👋 Salom! Men o‘yin botman.\n"
        "O‘yinni boshlash uchun /play yozing."
    )

@dp.message(Command("play"))
async def play_cmd(message: types.Message):
    number = random.randint(1, 100)
    games[message.from_user.id] = number
    await message.answer(
        "🎲 Men 1 dan 100 gacha son o‘yladim.\n"
        "Topishga harakat qiling! Sonni yozing:"
    )

@dp.message()
async def check_number(message: types.Message):
    user_id = message.from_user.id
    if user_id not in games:
        await message.answer("O‘yinni boshlash uchun /play yozing.")
        return

    try:
        guess = int(message.text)
    except ValueError:
        await message.answer("❗ Iltimos, son yozing.")
        return

    number = games[user_id]

    if guess < number:
        await message.answer("📉 Kattaroq sonni o‘ylang!")
    elif guess > number:
        await message.answer("📈 Kichikroq sonni o‘ylang!")
    else:
        await message.answer(f"🎉 Tabriklaymiz! Siz {number} sonini topdingiz!")
        del games[user_id]

async def main():
    print("🤖 O‘yin bot ishga tushdi!")
    await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())
