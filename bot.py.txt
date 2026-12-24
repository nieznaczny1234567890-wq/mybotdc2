import discord
from discord.ext import commands
import random

# Konfiguracja uprawnień (Intents) - WYMAGANE do czytania treści wiadomości
intents = discord.Intents.default()
intents.message_content = True

bot = commands.Bot(command_prefix="!", intents=intents)

# Zdarzenie uruchamiane, gdy bot jest gotowy do pracy
@bot.event
async def on_ready():
    print(f'Bot został uruchomiony jako {bot.user}!')

# Zdarzenie uruchamiane przy każdej nowej wiadomości
@bot.event
async def on_message(message):
    # Ignorujemy wiadomości od samego bota (żeby nie odpowiadał sam sobie w pętli!)
    if message.author == bot.user:
        return

    # Sprawdzamy, czy wiadomość została napisana na kanale o nazwie "chat"
    if message.channel.name == "chat":
        tresc = message.content.lower() # Zamieniamy tekst na małe litery dla łatwiejszego sprawdzania

        # Lista słów, na które bot zareaguje powitaniem
        powitania = ["cześć", "czesc", "hej", "siema", "elo", "witam", "dzień dobry"]
        odpowiedzi = [
            f"Cześć {message.author.mention}! Jak mija dzień?",
            f"Hej {message.author.mention}! Miło Cię widzieć.",
            f"Siema {message.author.mention}!"
        ]

        # Sprawdzamy, czy któreś z powitań znajduje się w wiadomości
        if any(slowo in tresc for slowo in powitania):
            await message.channel.send(random.choice(odpowiedzi))
        
        # Przykładowa inna reakcja, jeśli ktoś napisze coś z "co tam"
        elif "co tam" in tresc or "co u ciebie" in tresc:
            await message.channel.send("U mnie wszystko świetnie, dzięki że pytasz! A u Ciebie?")

    # Ważne: ta linijka pozwala na działanie normalnych komend z prefixem "!" w przyszłości
    await bot.process_commands(message)

# Uruchomienie bota - wklej tutaj swój TOKEN z Discord Developer Portal
bot.run("MTQyNDczODk2Njk5Njc4MzI5Nw.G1BFMj.KoTwpmXTTYhNUEpWi0DTjYpDU0_SVPwWoIUyiM")