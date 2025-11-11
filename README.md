# IronpeakBot
мой первый бот - Ironpeak level 2
[bot.py](https://github.com/user-attachments/files/23484083/bot.py)
import telebot

TOKEN = '8570522547:AAGLei6iutwru-OFmRotceo4n0X8hC5EZ_4'

bot = telebot.TeleBot(TOKEN)

@bot.messege_handler(func=lambda message:True)
def echo(massege):
    bot.reply_to(message, message.text)

print("БОГ ЗАПУЩЕН")
bot.polling()
